# Research: sources/rust/src/bootstrap/src/utils/job.rs

## Purpose
`job.rs` configures process-job behavior for bootstrap so child processes are managed appropriately, especially on Windows where process trees do not naturally terminate together on Ctrl-C.

## Important APIs and Data Structures
The public API is platform-gated `unsafe fn setup(build: &mut Build)`. On Unix except Haiku, it optionally lowers process-group priority via `libc::setpriority` when `build.config.low_priority` is set. On Haiku, Hermit, unsupported non-Unix/non-Windows targets, setup is a no-op. On Windows, the `for_windows` module creates and configures a Job Object.

The Windows implementation uses `JOBOBJECT_EXTENDED_LIMIT_INFORMATION`, `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, optional `JOB_OBJECT_LIMIT_PRIORITY_CLASS`, and assigns the current process to the job.

## Control Flow
`Build::build` calls `setup` before executing the build graph. Unix setup simply applies low priority when requested. Windows setup adjusts Windows Error Reporting mode, creates a job object, sets kill-on-close and optional low priority, assigns the current process, and intentionally leaks the handle so the OS closes it at process exit and terminates associated child processes.

## Dependencies
The module depends on `Build` and platform APIs: `libc` on Unix and the `windows` crate on Windows. The no-op platform branches have no runtime dependencies.

## Integration Points
This is a startup hook for the whole bootstrap invocation. Its behavior affects all child commands spawned later through `exec.rs` or external build tools.

## Risks
The API is unsafe because it calls platform APIs and mutates process-level state. The Windows implementation intentionally leaks the job handle. Failure to assign the process to the job is silently tolerated after closing the handle. Priority changes apply at process-group or job level and can affect all spawned work.

## Test and Build Signals
No listed tests target this file. Signals are mostly operational: on Unix low-priority builds should run with adjusted priority, and on Windows child processes should terminate when bootstrap exits. Failures would show up as orphaned child processes, unexpected priority behavior, or platform API assertion failures.
