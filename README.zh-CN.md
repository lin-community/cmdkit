# cmdkit

[English](README.md) | 简体中文

纯 Lin 安全本机命令执行、端口探测、监听表解析与跨平台服务控制工具箱。

- **100% `[pure]`**：零 FFI、零 `unsafe`、零外部依赖（仅使用 `std.process`、`std.net`、`std.fs`、`std.os`、`std.time`、`std.strings`）。
- **严禁 Shell 注入**：强制通过 `argv` 参数数组传给 `std.process.Command`，绝不拼装 `sh -c` 或 `cmd /c`。
- **全目标可移植**：4 个 Sans-IO 监听表解析器可在 `wasm32` / `js` / `bare` 等全部目标编译运行；OS 执行器在无系统支持的目标上优雅返回 `CmdKitErrorKind.Unsupported`。
- **离线可测**：基于闭包的 `CommandRunner` 内置 `NativeRunner(policy)` 与 `MockRunner(handler)`，支持确定性离线单测与权限审计。

## 环境要求

- Lin `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/cmdkit" = "0.1.6"
```

## 快速开始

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

// 纯 std.net 端口工具
let port = cmdkit.FindFreePort("127.0.0.1")
let open = cmdkit.IsPortOpen("127.0.0.1", 8080, 100)

// 纯 Sans-IO 监听表解析器
let linux = cmdkit.ParseLinuxProcNetTcp(procNetTcpText)
let ss = cmdkit.ParseSsListeners(ssText)
let lsof = cmdkit.ParseLsofListeners(lsofText)
let win = cmdkit.ParseWindowsNetstat(netstatText)

// 跨平台服务管理（严格服务名白名单）
let mock = cmdkit.MockRunner((_spec) => {
	.Ok(cmdkit.CommandOutput{ exitCode: 0; stdout: "active\n"; stderr: "" })
})
let info = cmdkit.ServiceStatus(mock, .Systemd, "nginx")
```

## 公开 API 概览

- **安全命令执行（`src/exec.lin`）**：`ExecPolicy`、`CommandSpec`、`CommandOutput`、`CommandRunner`、`ValidateCommandSpec`、`CheckOutputLimit`、`NativeRunner`、`MockRunner`、`RunStatusWithTimeout`、`RunWithTimeout`、`RunStreaming`。
- **端口与监听表（`src/ports.lin`、`src/ports_parse.lin`、`src/ports_parse_util.lin`）**：`PortBinding`、`FindFreePort`、`IsPortOpen`、`WaitPortReady`、`ParseLinuxProcNetTcp`、`ParseSsListeners`、`ParseLsofListeners`、`ParseWindowsNetstat`、`ListListeningPorts`、`FindPortOwner`。
- **服务控制（`src/service.lin`）**：`ServiceBackend`（`Systemd`、`SystemdUser`、`Launchd`、`Brew`、`WindowsSc`）、`ServiceState`（`Running`、`Stopped`、`Starting`、`Unknown`）、`ServiceInfo`、`ValidateServiceName`、`DetectDefaultBackend`、`ServiceStatus`、`StartService`、`StopService`、`RestartService`。
- **进程与释放端口（`src/proc.lin`）**：`KillPid`（硬拒绝 `pid <= 1`）、`ReleasePort`。
- **错误与常量（`src/cmdkit.lin`）**：`CmdKitErrorKind`、`CmdKitError`、`VERSION`、`DEFAULT_MAX_OUTPUT_BYTES`、`MAX_PARSE_INPUT_BYTES`。

## 已知限制

- `RunStatusWithTimeout` 使用 `Stdio.Null` 并提供确定性的硬超时强杀延迟（`timeoutMs` 已做 `I64_MAX / 1_000_000` 防溢出夹紧）。`RunWithTimeout` 与 `RunStreaming` 同样支持超时终止与 `Wait()` 回收，但在兄弟管道读取协程阻塞期间，定时器唤醒可能延迟至子进程关闭管道；如需无捕获输出的确定性硬超时强杀，请优先使用 `RunStatusWithTimeout`。
- Linux 下 `ListListeningPorts` 优先零子进程读取 `/proc/net/tcp` 与 `/proc/net/tcp6`，因内核不在此文件中暴露 PID，返回 `pid = 0`、`processName = ""`；需要 PID 时请解析 `ss -ltnp` 输出。
- `ReleasePort` 会拒绝终止 PID 不可用（`0`）或受保护（`<= 1`）的进程。
- `ValidateServiceName` 除限制 `^[a-zA-Z0-9._@-]{1,128}$` 外，还额外拒绝 `..` 与前导 `-`（防选项注入）。
- `DetectDefaultBackend()` 在 macOS 默认返回 `.Brew`，Linux 返回 `.Systemd`，Windows 返回 `.WindowsSc`，非 OS 目标返回 `.Unsupported`。

## 性能基准

实测于 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`，`v0.1.6`）：

| 基准项 | Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchParseLinuxProcNetTcp` | `4.4 us` | `205.6 MB/s` | `826 B` | `3` |
| `BenchParseSsListeners` | `4.8 us` | `122.9 MB/s` | `814 B` | `3` |
| `BenchParseLsofAndNetstat` | `4.5 us` | `179.1 MB/s` | `610 B` | `4` |
| `BenchValidateCommandSpec` | `400.7 ns` | — | `0 B` | `0` |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。面向 [Lin](https://github.com/linlang-dev/lin) 语言生态。
