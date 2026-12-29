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
"lin-community/cmdkit" = "0.1.4"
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
- **端口与监听表（`src/ports.lin`、`src/ports_parse.lin`）**：`PortBinding`、`FindFreePort`、`IsPortOpen`、`WaitPortReady`、`ParseLinuxProcNetTcp`、`ParseSsListeners`、`ParseLsofListeners`、`ParseWindowsNetstat`、`ListListeningPorts`、`FindPortOwner`。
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

实测于 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --samples 5 --time 200ms`）：

| 基准项 | `0.1.3` | `0.1.4` | 加速比 | 堆分配 (`0.1.3 -> 0.1.4`) |
|---|---|---|---|---|
| `BenchParseLinuxProcNetTcp` | `12.3 us` (`74.3 MB/s`) | **`3.5 us`** (`259.3 MB/s`) | **3.51×** | `6.0 KB / 92a` -> **`819 B / 3a`** |
| `BenchParseSsListeners` | `10.2 us` (`57.4 MB/s`) | **`3.7 us`** (`156.2 MB/s`) | **2.76×** | `3.2 KB / 48a` -> **`824 B / 3a`** |
| `BenchParseLsofAndNetstat` | `11.0 us` (`72.7 MB/s`) | **`3.9 us`** (`203.7 MB/s`) | **2.82×** | `4.1 KB / 46a` -> **`608 B / 4a`** |
| `BenchValidateCommandSpec` | `791.0 ns` | **`358.2 ns`** | **2.21×** | `112 B / 2a` -> **`0 B / 0a`** |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。面向 [Lin](https://github.com/linlang-dev/lin) 语言生态。
