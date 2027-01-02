# cmdkit

English | [简体中文](README.zh-CN.md)

Pure-Lin safe local command execution, port probing, listening-table parsing, and cross-platform service control toolkit.

- **100% `[pure]`**: zero FFI, zero `unsafe`, zero external dependencies (only `std.process`, `std.net`, `std.fs`, `std.os`, `std.time`, `std.strings`).
- **No shell injection**: always passes arguments verbatim via `argv` arrays; never constructs `sh -c` or `cmd /c`.
- **Portable**: Sans-IO listening table parsers compile on every Lin target including `wasm32`, `js`, and `bare`; OS executors gracefully return `CmdKitErrorKind.Unsupported` where unavailable.
- **Testable**: closure-based `CommandRunner` ships with `NativeRunner(policy)` and `MockRunner(handler)` for deterministic offline CI tests.

## Requirements

- Lin `>= 0.22.0`

## Install

```toml
[dependencies]
"lin-community/cmdkit" = "0.1.6"
```

## Quick Start

```lin
import cmdkit
import std.strings

let policy = cmdkit.ExecPolicy{
	allowedPrograms: ["/bin/echo"]
	maxOutputBytes: 65536
	requireAllowlist: true
}
let runner = cmdkit.NativeRunner(policy)

match (runner.run)(cmdkit.CommandSpec{ program: "/bin/echo"; args: ["hello; not-a-shell"] }) {
	.Ok(out) => Println(out.stdout.Trim())
	.Err(e) => Println(e.ToString())
}

// Pure std.net port helpers
let port = cmdkit.FindFreePort("127.0.0.1")
let open = cmdkit.IsPortOpen("127.0.0.1", 8080, 100)

// Pure Sans-IO listener table parsers
let linux = cmdkit.ParseLinuxProcNetTcp(procNetTcpText)
let ss = cmdkit.ParseSsListeners(ssText)
let lsof = cmdkit.ParseLsofListeners(lsofText)
let win = cmdkit.ParseWindowsNetstat(netstatText)

// Service management (with strict name allowlist)
let mock = cmdkit.MockRunner((_spec) => {
	.Ok(cmdkit.CommandOutput{ exitCode: 0; stdout: "active\n"; stderr: "" })
})
let info = cmdkit.ServiceStatus(mock, .Systemd, "nginx")
```

## Public API Overview

- **Execution (`src/exec.lin`)**: `ExecPolicy`, `CommandSpec`, `CommandOutput`, `CommandRunner`, `ValidateCommandSpec`, `CheckOutputLimit`, `NativeRunner`, `MockRunner`, `RunStatusWithTimeout`, `RunWithTimeout`, `RunStreaming`.
- **Ports (`src/ports.lin`, `src/ports_parse.lin`, `src/ports_parse_util.lin`)**: `PortBinding`, `FindFreePort`, `IsPortOpen`, `WaitPortReady`, `ParseLinuxProcNetTcp`, `ParseSsListeners`, `ParseLsofListeners`, `ParseWindowsNetstat`, `ListListeningPorts`, `FindPortOwner`.
- **Services (`src/service.lin`)**: `ServiceBackend` (`Systemd`, `SystemdUser`, `Launchd`, `Brew`, `WindowsSc`), `ServiceState` (`Running`, `Stopped`, `Starting`, `Unknown`), `ServiceInfo`, `ValidateServiceName`, `DetectDefaultBackend`, `ServiceStatus`, `StartService`, `StopService`, `RestartService`.
- **Processes (`src/proc.lin`)**: `KillPid` (hard-rejects `pid <= 1`), `ReleasePort`.
- **Errors (`src/cmdkit.lin`)**: `CmdKitErrorKind`, `CmdKitError`, `VERSION`, `DEFAULT_MAX_OUTPUT_BYTES`, `MAX_PARSE_INPUT_BYTES`.

## Known Limitations

- `RunStatusWithTimeout` runs with `Stdio.Null` and provides deterministic hard-kill latency (`timeoutMs` clamped against `I64_MAX / 1_000_000` overflow). `RunWithTimeout` and `RunStreaming` also kill and reap timed-out children; however, when sibling pipe-reader coroutines block on pipe reads, timer wakeups may wait until the child closes its pipes. Prefer `RunStatusWithTimeout` when deterministic hard-kill latency without captured stdout/stderr is required.
- On Linux, `ListListeningPorts` prefers zero-subprocess `/proc/net/tcp` and `/proc/net/tcp6`, which report `pid = 0` and `processName = ""` because Linux does not map socket inodes to PIDs in `/proc/net/tcp*`. Use `ParseSsListeners` when `ss -ltnp` output is available.
- `ReleasePort` refuses to terminate processes whose PID is unavailable (`0`) or protected (`<= 1`).
- Service names starting with `-` and containing `..` are rejected in addition to enforcing `^[a-zA-Z0-9._@-]{1,128}$`.
- `DetectDefaultBackend()` returns `.Brew` on macOS, `.Systemd` on Linux, `.WindowsSc` on Windows, and `.Unsupported` on non-OS targets.

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`, `v0.1.6`):

| Benchmark | Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchParseLinuxProcNetTcp` | `4.4 us` | `205.6 MB/s` | `826 B` | `3` |
| `BenchParseSsListeners` | `4.8 us` | `122.9 MB/s` | `814 B` | `3` |
| `BenchParseLsofAndNetstat` | `4.5 us` | `179.1 MB/s` | `610 B` | `4` |
| `BenchValidateCommandSpec` | `400.7 ns` | — | `0 B` | `0` |

## License

Apache-2.0 — see [LICENSE](LICENSE). Built for [Lin](https://github.com/linlang-dev/lin).
