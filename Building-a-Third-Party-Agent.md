# Building a Third-Party Agent

Havoc fully supports custom implants ("service agents") through the **Service API**: a WebSocket endpoint on the teamserver that your *agent controller* connects to. Your controller registers the agent type, receives operator tasking, receives raw implant traffic from listeners, and pushes output back. Your implant itself never needs to know anything about Havoc beyond a 12-byte header.

This works because every listener funnels implant traffic through a single dispatch point (`parseAgentRequest`) with **two sides**: magic value `0xDEADBEEF` goes to the built-in Demon handler, any other magic value is forwarded to *your* controller via the Service API (teamserver-side, that path is the `handleServiceAgent` handler). Conceptual overview: [[Handlers]].

Terminology used here and across the wiki: a **listener** is the socket + configuration on the teamserver; a **handler** is the teamserver-side request-processing logic behind it (`teamserver/pkg/handlers/`); your external component that connects over the Service WebSocket is the **controller**; and the binary running on the target is the **implant**. Reference implementations: [Talon](https://github.com/HavocFramework/Talon) (example agent) and [havoc-py](https://github.com/HavocFramework/havoc-py) (Python Service-API library).

## Architecture

```
 operator client ──► teamserver ──(Service WS)──► YOUR controller ──► builds/tasks
                          ▲                            ▲
 implant ──HTTP POST──► listener ──(parseAgentRequest──► forwarded raw bytes,
                          │          magic-value match)  replies proxied back
                          └──────── response bytes ◄─────┘
```

Key points:

- The teamserver does **no crypto** on service-agent traffic. Your protocol/encryption is entirely yours.
- Any listener (HTTP/HTTPS or External) can carry your agent: traffic is dispatched purely by the **magic value** in the implant header.
- The Service connection is **stateful**: if your controller disconnects, all its registered agents/listeners are unregistered (`ClientClose`).

## Step by step

### 1. Enable the Service API

Add to the teamserver profile and restart:

```hcl
Service {
    Endpoint = "service-endpoint"
    Password = "service-password"
}
```

### 2. Connect and authenticate

Connect a WebSocket to `wss://<teamserver-host>:<teamserver-port>/service-endpoint` (same port as the operator interface; the teamserver is TLS-only). First message:

```json
{ "Head": { "Type": "Register" }, "Body": { "Password": "service-password" } }
```

Response: `{"Head":{"Type":"Register"},"Body":{"Success":true}}` (compared as hex SHA3-256).

### 3. Register your agent type

```json
{
  "Head": { "Type": "RegisterAgent" },
  "Body": { "Agent": {
      "Name": "Talon",
      "MagicValue": "0x74616c6f",
      "Author": "you",
      "Description": "My custom agent",
      "SupportedOS": ["Windows", "Linux"],
      "Formats": [ { "Name": "Executable", "Extension": "exe" } ],
      "Commands": [
        { "Name": "shell", "Description": "run a shell command", "Help": "",
          "NeedAdmin": false, "Mitr": [],
          "Params": [ { "Name": "command", "IsFilePath": false, "IsOptional": false } ] }
      ],
      "BuildingConfig": { ... }
  } }
}
```

- `MagicValue`: hex string, lowercase `0x` prefix. Must **not** be `0xdeadbeef` (Demon). Matching is `registered == fmt.Sprintf("0x%x", header.MagicValue)`.
- On success the teamserver broadcasts a `Service/AgentRegister` event and every connected client adds your agent type (with its commands and autocomplete) to the UI.

### 4. (Optional) Register a listener / ExternalC2 endpoint

- `Listener/ListenerAdd` registers a listener *type* (name + UI form fields `Items`) shown in the client's listener dialog.
- `Listener/ListenerAddExC2` with `Head.RequestID`, `Body.Name`, `Body.Endpoint` asks the teamserver to expose `POST /<Endpoint>` that feeds bodies into `parseAgentRequest`, a ready-made ingress for your implant. Reply: same `RequestID`, `Body.ExC2 = {"Success": bool, "Error": "...", "Name": "..."}`.
- `Listener/ListenerStart` publishes a running listener instance to clients (`Name, Protocol, Host, PortBind, Error, Status, Info`).
- Alternatively your implant can simply check in to a normal Demon-style HTTP listener; magic-value dispatch works there too (but the profile's URI/UA/header validation applies).

### 5. Implant check-in format

Your implant POSTs to any listener:

```
[ Size       ] 4 bytes big-endian   (informational only — the teamserver does not validate it
                                      against the body; it is echoed back in AgentHeader.Size)
[ MagicValue ] 4 bytes big-endian   (your registered magic)
[ AgentID    ] 4 bytes big-endian   (your session id)
[ Data ...   ] arbitrary bytes — delivered to you as base64 (minimum 4 bytes: requests with
                                      fewer than 4 body bytes are rejected outright, handlers.go:36-38)
```

The teamserver forwards this to your controller as `Agent/AgentResponse` (with a `RandID` and the parsed header as hex strings) and **blocks** until you answer with the same `RandID`, with a **5-minute timeout** (`pkg/service/agent.go:16`); if you don't reply in time, the request fails and the implant receives no response. Your base64-decoded `Response` bytes are written verbatim as the HTTP response body. Also note the **ownership model**: only the controller connection that registered a session may task it or send output for it; register and operate from the same WebSocket connection. Full message shapes: [[Service API Reference]].

### 6. Create the session in the UI

On first contact, send `Agent/AgentRegister`:

```json
{
  "Head": { "Type": "Agent" },
  "Body": {
    "Type": "AgentRegister",
    "AgentHeader": { "Size": "123", "MagicValue": "74616c6f", "AgentID": "aabbccdd" },
    "RegisterInfo": {
      "Hostname": "...", "Username": "...", "Domain": "...",
      "InternalIP": "...", "Process Name": "...", "Process Path": "...",
      "Process ID": "1234", "Process Parent ID": "4321", "Process Arch": "...",
      "Process Elevated": "1", "OS Version": "10.0.1.0.19041", "OS Build": "...",
      "OS Arch": "x64", "SleepDelay": "5"
    }
  }
}
```

`MagicValue`/`AgentID` are parsed as hex (no `0x` prefix), `Size` as decimal. Field-format gotchas (`teamserver/pkg/agent/agent.go:216-326`):

- **`OS Version` needs 5 dot-separated integers**: `major.minor.workstation.servicepack.build`, e.g. `10.0.1.0.19041` → "Windows 10". Fewer than 5 parts silently yields `OSVersion: "Unknown"` in the UI (`agent.go:289-296, 1443-1447`); `10.0.19041` is **not** valid.
- **All RegisterInfo keys are optional.** An absent key leaves the field zero-valued (`"Unknown"`/`""`/`0`); non-numeric `Process ID` / `Process Parent ID` / `SleepDelay` silently become 0.
- `Process Elevated` accepts a JSON number `1` or the strings `"1"`/`"true"`; `SleepDelay` also accepts a JSON number.
- **The session's NameID is your AgentID as 8-digit zero-padded hex** (`%08x`, `agent.go:227`): `"aabbccdd"` stays, but `"1"` becomes `"00000001"`. Later `AgentOutput.Body.AgentID` and tasking must use this **padded** form.

The teamserver then emits a NewSession event and operators see the session.

### 7. Handle tasking

When an operator runs one of your commands, you receive `Agent/AgentTask` with `Task: "Add"`, the agent map, and `Command` = the operator-supplied fields (`TaskID`, `CommandID`, `CommandLine`, plus your command's params). Translate that into your implant's tasking and deliver it through the check-in channel.

### 8. Send output back

Send `Agent/AgentOutput` with `Body.AgentID` (string) and `Body.Callback` (a map rendered in the console, broadcast with command id `0x80` = `HAVOC_CONSOLE_MESSAGE`). For file loot set `Callback.MiscType = "download"` with `FileName` and base64 `Content`; the file is saved under `data/loot/...`.

### 9. Payload builds

When an operator builds a payload of your agent type (Attack → Payload) you receive `Agent/AgentBuild` (`Body.ClientID`, `Body.Config`, `Body.Options.{Listener,Arch,Format}`). Build your implant and answer with `Agent/AgentBuild` containing either `{"FileName": "...", "Payload": "<base64>"}` (delivered to that operator) or `{"Type": "...", "Message": "..."}` (console message).

## Gotchas

- `AgentHeader` values are **strings**: `MagicValue`/`AgentID` hex, `Size` decimal.
- Register `MagicValue` lowercase with the `0x` prefix; that's exactly what the matcher produces.
- `ListenerShutdown` is declared in the constants but never handled in the dispatch switch, so there is no clean shutdown message in this version.
- Keep the Service WebSocket alive; reconnecting requires re-registering everything.
- Demon and your agent can coexist on the same listener; dispatch is per-packet by magic value.
