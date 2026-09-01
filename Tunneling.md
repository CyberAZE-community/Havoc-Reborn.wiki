# Tunneling: SOCKS5 & Reverse Port-Forward

Havoc can tunnel traffic through a Demon agent in two ways. Both ride on the socket sub-commands of `DEMON_COMMAND_SOCKET (2540)`: socket ops `OPEN 0x10`, `READ 0x11`, `WRITE 0x12`, `CLOSE 0x13`, `CONNECT 0x14` (`teamserver/pkg/agent/commands.go`, `payloads/Demon/include/core/Socket.h`).

## SOCKS5 (`socks add <port>`)

- Console command `socks add <port>` makes the **teamserver** bind `0.0.0.0:<port>` as a SOCKS5 server (`socks.NewSocks`, `teamserver/pkg/socks/socks.go` + `util.go`). ⚠️ **CONNECT-only**: BIND and UDP ASSOCIATE are explicitly rejected with `CommandNotSupported` / `AddressTypeNotSupported` (`teamserver/pkg/socks/util.go:261-267`); despite the "full SOCKS5" branding, only TCP proxying works.
- Each accepted connection is multiplexed over the agent's C2 channel: the teamserver tasks the agent with socket open/connect/read/write/close operations, and the agent performs the actual TCP connections from the target network.
- Management: `socks list`, `socks kill <id>`, `socks clear` (sub-commands `SOCKSPROXY_ADD 5`, `LIST 6`, `REMOVE 7`, `CLEAR 8`).
- The listener is bound by the **teamserver**, not the client. Anyone who can reach the teamserver host on that port can use the tunnel, so firewall it accordingly.
- Authentication: **NOAUTH only**. The negotiation accepts only method `0x00` (no username/password) and answers `0xFF` (no acceptable methods) otherwise (`teamserver/pkg/agent/demons.go`, `socks add` handler).
- Operational tips: set `sleep 0` (interactive mode) on the agent while tunneling; high sleep times make proxied connections painfully slow. Recommended client is **proxychains-ng** with `proxy_dns` enabled so DNS names are resolved through the proxy (by the agent side) instead of locally.

## Reverse port-forward (`rportfwd`)

- `rportfwd add <lport> <fwdhost> <fwdport>` opens a listener on the **target host** (via the agent) and forwards connections back through the teamserver to `fwdhost:fwdport`.
- Sub-commands: `RPORTFWD_ADD 0`, `RPORTFWD_ADDLCL 1` (add local), `LIST 2`, `CLEAR 3`, `REMOVE 4`.
- Console: `rportfwd list`, `rportfwd remove <id>`, `rportfwd clear`.

## Implementation pointers

- Teamserver side: `teamserver/pkg/socks/` (SOCKS5 protocol), socket tasking built in `pkg/agent/demons.go` (`TaskPrepare` for `COMMAND_SOCKET`, SOCKS startup around `demons.go:1788`).
- Implant side: `payloads/Demon/src/core/Socket.c`: socket job objects, channel read/write, and the pivot/HTTP transport relay.

Note for third-party agents: tunneling is Demon-specific tradecraft. A service agent that wants SOCKS support must implement the equivalent in its own controller. The teamserver SOCKS server is wired to Demon's socket sub-protocol.

## SMB pivots (`pivot`)

- Pivoting is **SMB named-pipe only** (`payloads/Demon/src/core/Pivot.c`, `SmbPivots` list). There is no TCP/UDP pivot.
- Wire sub-commands (`teamserver/pkg/agent/commands.go:109-112`): `DEMON_PIVOT_LIST 1`, `SMB_CONNECT 10`, `SMB_DISCONNECT 11`, `SMB_COMMAND 12`.
- Console: `pivot list` shows the pivot graph rooted at the agent, `pivot connect <pipe>` links a child Demon over its named pipe, `pivot disconnect <id>` unlinks it.
- All traffic for the child agent is relayed through the parent: the teamserver routes tasks down the pivot chain via the parent's C2 channel, and the parent relays them over the pipe (check-in option `DEMON_CHECKIN_OPTION_PIVOTS = 1`, `payloads/Demon/include/core/Command.h:97`). Link graphs appear in the client's Session Graph view.
