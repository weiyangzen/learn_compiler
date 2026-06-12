# Research: sources/rust/compiler/rustc_thread_pool/tests/stack_overflow_crash.rs

## Purpose
This integration test verifies that worker stack-size configuration affects real stack overflow behavior. It ensures a small configured stack crashes on deep recursion while a larger configured stack allows the same work to complete.

## Important APIs/Data Structures
The test uses `ThreadPoolBuilder::stack_size`, subprocess execution through `std::process::Command`, platform exit-status helpers, and optional Unix `libc::setrlimit` to disable core dumps.

`force_stack_overflow` recursively allocates a 1 MiB stack buffer and uses `std::hint::black_box` to prevent optimization from removing it.

## Control Flow
The main `stack_overflow_crash` test invokes ignored tests in subprocesses with `--ignored --exact`. It first runs `run_with_small_stack` and expects failure with platform-appropriate code/signal, then runs `run_with_large_stack` and expects exit code zero.

The ignored helpers call `run_with_stack`, which builds a pool with the requested stack size and runs the recursive overflow workload inside `pool.install`.

## Dependencies
The file depends on `std::env`, `std::process`, Unix or Windows exit status extensions, optional Unix `libc`, and `rustc_thread_pool::ThreadPoolBuilder`.

## Integration Points
This validates builder stack-size propagation into worker thread creation and confirms `install` actually executes on workers with that configured stack.

## Risks
Stack overflow behavior is platform-sensitive and can abort the process, so the test isolates dangerous cases in subprocesses. Signal and exit-code expectations differ between Unix, Linux, and Windows. The Windows path is currently marked by a FIXME and the main test only runs on Unix.

## Test/Build Signals
The main test is ignored outside Unix. Passing it on Linux expects a small-stack subprocess to terminate with `SIGABRT` or `SIGSEGV` and a large-stack subprocess to finish normally.
