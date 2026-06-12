# Research: sources/rust/library/std/src/sys/process/unix/fuchsia.rs

## Purpose
Implements the process backend for Fuchsia, which exposes a Unix-facing `std::process` surface while using Zircon and fdio spawning instead of fork/exec.

## Important APIs and Data Structures
Extends the shared `Command` with `spawn`, `exec`, and `do_exec`. Defines `Process` around a Zircon `Handle`, `ExitStatus(i64)`, and `ExitStatusError(NonZero<i64>)`.

## Control Flow
`spawn` captures env, rejects pending NUL errors, sets up stdio, calls `do_exec`, and returns the process handle with parent pipes. `do_exec` maps `ChildStdio` into `fdio_spawn_action_t` transfer actions, cloning inherited fds when possible and treating Fuchsia null stdio as no action. It runs `pre_exec` callbacks, then calls `fdio_spawn_etc` with job, loader service, namespace, environ, and UTC clock cloning flags. `wait` and `try_wait` wait for `ZX_TASK_TERMINATED` and query `ZX_INFO_PROCESS`.

## Dependencies
Depends on `crate::sys::pal::fuchsia` bindings, Zircon handle/status helpers, shared Unix command structures, and fdio spawn APIs.

## Integration Points
Selected by `unix/mod.rs` for `target_os = "fuchsia"`. Uses common Unix command storage but custom process handle and exit-status behavior.

## Risks
`exec` and signal APIs are unimplemented because Fuchsia lacks direct equivalents. `ExitStatus::into_raw` imitates traditional Unix wait status and panics if the Fuchsia return code cannot fit in 8 bits.

## Test and Build Signals
No local tests in this file. Build signals come from Fuchsia cfg compilation and common tests that are not excluded for Fuchsia.
