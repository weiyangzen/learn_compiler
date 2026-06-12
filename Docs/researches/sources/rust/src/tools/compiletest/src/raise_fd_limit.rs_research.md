# Research: sources/rust/src/tools/compiletest/src/raise_fd_limit.rs

## Purpose

`raise_fd_limit.rs` raises the process file descriptor soft limit on Apple platforms so highly parallel compiletest runs have enough descriptors for child processes and files.

## Important APIs and Data Structures

- `unsafe fn raise_fd_limit()` is platform-specific.
- On Apple targets it calls `sysctl`, `getrlimit`, and `setrlimit`.
- On non-Apple targets it is a no-op with the same signature.

## Control Flow

The Apple implementation reads `kern.maxfilesperproc`, reads the current `RLIMIT_NOFILE`, and increases the soft limit to the smaller of that sysctl value and the hard limit if the current soft limit is lower.

## Dependencies

The Apple path depends on `libc`, raw pointers, resource limit types, `size_of_val`, `cmp`, and `io::Error`. The non-Apple path has no runtime dependencies.

## Integration Points

`lib.rs` calls this during process setup before running tests in parallel.

## Risks

The function is unsafe and contains FIXME notes for documenting caller contracts and syscall soundness. It panics on syscall failures. It only increases limits and never lowers them.

## Test and Build Signals

Build signals are successful compilation on Apple and non-Apple targets. Runtime signals on macOS are fewer descriptor-exhaustion failures during parallel compiletest execution.
