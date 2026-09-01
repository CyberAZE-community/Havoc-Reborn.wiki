# Building From Source

## One-shot build (root `makefile`)

```bash
make ts-build       # teamserver: runs teamserver/Install.sh, go build, setcap
make client-build   # client: git submodules, cmake, clones the Modules repo
```

- `make ts-build` → `teamserver/Install.sh`, then `go build -o ../havoc main.go`. By default it no longer touches privileges; run `make ts-build SETCAP=1` to also `sudo setcap cap_net_bind_service=+ep havoc` (lets the teamserver bind ports < 1024 unprivileged).
- `make client-build` → `git submodule update --init --recursive`, CMake build in `client/Build`, **and clones `github.com/CyberAZE-community/Modules` (branch `dev`) into `client/Modules/`** (the Python modules referenced by `client/config.toml`). Note: this is the **fork's** Modules repo, not upstream `HavocFramework/Modules`.
- Other targets: `client-build-mac` (macOS client build; also patches `client/external/toml/toml/exception.hpp` with `exception_mac.hpp`, a macOS-specific toml fix), `dev-ts-compile` (teamserver build without Install.sh), `ts-cleanup`, `client-cleanup`, `clean`. The default `all` target runs `ts-build client-build`.
- **CMake compiler note**: `client/CMakeLists.txt:12-13` unconditionally hardcodes `/usr/bin/x86_64-w64-mingw32-g{cc,++}` as the C/C++ compiler and adds `-fpermissive`; on machines without MinGW at that exact path, CMake configuration fails before anything else is checked.

## Teamserver dependencies

`teamserver/Install.sh` (Debian/Ubuntu-style):

- apt packages: `golang-go nasm mingw-w64 wget` (plus build essentials)

The shipped profiles point `Teamserver.Build` at the system compilers (`/usr/bin/x86_64-w64-mingw32-gcc`, `/usr/bin/i686-w64-mingw32-gcc`, `/usr/bin/nasm`). Older revisions downloaded musl.cc toolchains into `data/`, but those URLs are dead (fixed in [issue #30](https://github.com/CyberAZE-community/Havoc/issues/30)). The teamserver needs a working MinGW + nasm to compile Demon payloads; without them payload generation fails.

A Docker build exists at `teamserver/Teamserver-Dockerfile`: it builds **this fork's** local source (build context = repo root): `docker build -f teamserver/Teamserver-Dockerfile .`. Jenkins pipelines are at `assets/Havoc-Teamserver.groovy` / `assets/Havoc-Client.groovy`.

## Client dependencies

Qt5 dev packages: `qtbase5-dev` **and `libqt5websockets5-dev`** (Qt5 Sql comes with qtbase5-dev). Python 3 development headers (`python3-dev` / `libpython3-dev`).

**Python version:** any Python 3 works; the build uses modern CMake `find_package(Python 3 COMPONENTS Interpreter Development)` (`client/CMakeLists.txt`), which auto-detects the newest installed Python (verified building against Python 3.12). The old "Python 3.10 required" note in the original WIKI.MD is outdated; the deprecated `FindPythonLibs` module that effectively pinned older Pythons is no longer used. Only the macOS/brew include path in CMakeLists still hardcodes `python3.10`.

Git submodules must be initialized before building (`git submodule update --init --recursive`, done automatically by `make client-build`): `client/external/{json,spdlog,toml}`. A missing `nlohmann/json.hpp` error means the submodules are not checked out.

Built with CMake into `client/Build`; the resulting binary is written to `client/Havoc`.

## Running

CI (GitHub Actions, `.github/workflows/`) builds both the teamserver and the client on every push; docs-only changes are excluded via `paths-ignore` (`**.md`, `LICENSE`, `assets/**`, etc.).

The build produces a single `havoc` binary (plus `client/Havoc`):

```bash
./havoc server --profile profiles/havoc.yaotl   # teamserver
./havoc client                                  # execs the Qt client
```

Flags: `--default`/`-d` loads `data/havoc.yaotl`; `--debug-dev` compiles Demon with `-DDEBUG`; `--send-logs` compiles it with `-DSEND_LOGS` (implant streams debug logs over C2). See [[Teamserver]].

## Known build issues (from the repo's own WIKI.MD)

- **`Python.h` missing** when building the client → install `python3-dev` / `libpython3-dev`. (The old advice to install specifically `python3.10-dev` is outdated; see above.)
- **Qt version / `QTime` errors** → caused by building against the wrong Qt5 version; make sure Qt5 (not Qt6) dev packages are used.
- **Implant compile failures** (upstream issue #105) → usually a missing/broken MinGW toolchain; re-run `teamserver/Install.sh` and check the `Teamserver.Build` paths in your profile.
