# Research: sources/rustup/src/cli/job.rs

## Purpose

`job.rs` manages process-tree cleanup semantics, primarily for Windows. It gives rustup proxy executions Cargo-like behavior where Ctrl-C and process termination can tear down spawned child processes consistently.

## Important APIs and Data Structures

- `setup()` returns an optional platform-specific `Setup` guard.
- On Unix, `Setup` is `()` and setup always succeeds.
- On Windows, `Setup` owns a `Handle` to a Job Object.
- Windows code uses `CreateJobObjectW`, `SetInformationJobObject`, `AssignProcessToJobObject`, and `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`.

## Control Flow

Unix setup is a no-op because terminal signals generally target the process group. Windows setup creates a job object, configures it to kill contained processes when the last handle closes, and assigns the current process to the job. When the guard drops during normal shutdown, it clears the kill-on-close limit so normal child processes are not killed simply because rustup exits.

All setup errors are intentionally ignored by returning `None`; this allows rustup to run on systems where nested job objects or the needed APIs are unavailable.

## Dependencies

The module depends on platform cfgs, `windows_sys` Job Object and threading APIs on Windows, and tracing for Windows drop-time diagnostics.

## Integration Points

`proxy_mode.rs` calls `job::setup()` before running proxied tools. That keeps child `rustc`, `cargo`, or other tool invocations tied to rustup's lifetime on Windows.

## Risks

Windows job object behavior is subtle: keeping kill-on-close enabled on normal exit would terminate children unexpectedly, while failing to enable it weakens Ctrl-C cleanup. Ignoring setup errors is deliberate but means some environments do not get the stronger cleanup behavior. Unsafe Windows API calls require correct handle lifetime management.

## Test and Build Signals

Build signals include successful Unix and Windows cfg compilation. Runtime signals include proxy command trees being killed on Ctrl-C on Windows, normal child processes surviving expected rustup exits, no handle leaks, and no failures on older Windows or already-jobbed processes.
