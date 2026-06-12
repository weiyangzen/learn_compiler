# Research: sources/rust/src/tools/miri/tests/utils/miri_extern.rs

## Purpose
This utility module declares Miri-specific extern functions and host fallbacks used throughout the test suite.

## Important APIs/data structures
Important APIs include `MiriFrame`, backtrace helpers, allocation id and borrow-state hooks, stdout/stderr hooks, allocation tracking, host-target path conversion, provenance GC, symbolic alignment, and GenMC hooks. File-local definitions include `MiriFrame`, `miri_static_root`, `miri_backtrace_size`, `miri_get_backtrace`, `miri_resolve_frame`, `miri_resolve_frame_names`, `miri_start_unwind`, `miri_get_alloc_id`, `miri_print_borrow_state`, `miri_pointer_name`, `miri_write_to_stdout`, `miri_write_to_stderr`, `miri_alloc`, `miri_dealloc`, `miri_track_alloc`, `miri_host_to_target_path`, `miri_run_provenance_gc`, `miri_promise_symbolic_alignment`, and others.

## Control flow
Control flow is helper-oriented: tests call into `MiriFrame`, `miri_static_root`, `miri_backtrace_size`, `miri_get_backtrace`, `miri_resolve_frame`, `miri_resolve_frame_names`, `miri_start_unwind`, `miri_get_alloc_id`, `miri_print_borrow_state`, `miri_pointer_name`, `miri_write_to_stdout`, `miri_write_to_stderr`, which perform small filesystem, IO, libc, Miri-extern, or nondeterminism operations and return results to the caller.

## Dependencies
Direct dependencies include `use std::ffi::CStr;`, `use std::io::Write;`.

## Integration points
Integration point is Miri tests that import `tests/utils` directly or through `mod utils`; these helpers abstract unstable Miri externs and platform APIs.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
