# Research: sources/rustup/src/cli/proxy_mode.rs

## Purpose

`proxy_mode.rs` implements rustup's proxy behavior. When the rustup binary is invoked under a tool name such as `rustc` or `cargo`, this module resolves the active toolchain and runs the corresponding tool binary.

## Important APIs and Data Structures

- `main(arg0, current_dir, process)` is the proxy entry point.
- It parses an optional leading `+toolchain` argument as `ResolvableLocalToolchainName`.
- It builds `cmd_args` from the remaining process arguments.
- It sets `RUSTUP_TOOLCHAIN_SOURCE` on the spawned command to identify why the toolchain was selected.

## Control Flow

Proxy execution first runs self-updater cleanup, then installs the job guard. It examines the first user argument; if it begins with `+`, the value is parsed as a command-line toolchain override and omitted from the proxied command arguments. The module builds a `Cfg`, resolves either the explicit toolchain or the ambient local toolchain, creates the tool command from the selected toolchain, and runs it in the current directory with the remaining arguments.

## Dependencies

The module depends on `job`, `self_update`, command execution helpers, `Cfg`, `ActiveSource`, `Process`, and `ResolvableLocalToolchainName`.

## Integration Points

`rustup-init.rs` dispatches here for executable names that are proxyable but not `rustup` or installer names. The selected toolchain and source must align with `rustup_mode` commands such as `which`, `run`, `default`, and overrides.

## Risks

Argument slicing must preserve all arguments except an actual leading `+toolchain`; off-by-one errors would change tool behavior. Proxy recursion must be guarded by the executable entry point. Cleanup of a stale self-updater happens before proxying, so failures there can affect ordinary tool runs. Incorrect source labeling can confuse diagnostics.

## Test and Build Signals

Signals include proxy invocations with and without `+toolchain`, invalid plus-toolchain errors, argument forwarding tests, active override/default selection, `RUSTUP_TOOLCHAIN_SOURCE` visibility, Windows process-tree handling through `job`, and stale `rustup-init` cleanup before proxy execution.
