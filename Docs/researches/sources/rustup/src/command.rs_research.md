# Research: sources/rustup/src/command.rs

## Purpose

This module runs proxied tool commands from rustup. It prepares a `std::process::Command`, appends user arguments, ensures stdin inheritance, and then either replaces the current process on Unix or waits for the child process on Windows.

## Important APIs and Data Structures

The single exported function is `run_command_for_dir<S>(cmd, arg0, args) -> Result<ExitStatus>`, where `S: AsRef<OsStr> + Debug`. It wraps failures in `RustupError::RunningCommand` using the supplied `arg0`.

## Control Flow

The function adds all arguments to the command and sets stdin to inherit from the parent process. It then calls a platform-local `exec` helper. On Unix, `CommandExt::exec` replaces the current process image; the returned error is converted to `io::Result<ExitStatus>` because successful exec never returns. On Windows, it installs a console control handler that ignores Ctrl-C in the rustup process so the child can handle it, then calls `cmd.status()`.

## Dependencies

It depends on `anyhow::Context`, `RustupError`, standard process APIs, Unix `CommandExt`, and Windows `SetConsoleCtrlHandler`.

## Integration Points

Proxy execution paths use this function after resolving active toolchains and constructing the actual tool command. It is the final boundary from rustup control logic to the executed Rust tool.

## Risks

Unix success does not return, so callers must not expect cleanup after this call. Windows handler installation is process-global and failure aborts command execution. Mocked stdin inheritance is called out as unsupported for some tests.

## Test/Build Signals

There are no local tests. Platform-specific compilation checks the Unix and Windows `exec` helpers. Behavior is indirectly covered by proxy/integration tests that spawn rustup-managed tools.
