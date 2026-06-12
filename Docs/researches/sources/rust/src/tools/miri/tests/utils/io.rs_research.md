# Research: sources/rust/src/tools/miri/tests/utils/io.rs

## Purpose
This utility module implements minimal stdout/stderr writers that route formatted output through Miri extern hooks.

## Important APIs/data structures
Important APIs are `MiriStderr`, `MiriStdout`, `fmt::Write`, and `miri_write_to_stdout`/`miri_write_to_stderr`. File-local definitions include `MiriStderr`, `write_str`, `MiriStdout`.

## Control flow
Control flow is helper-oriented: tests call into `MiriStderr`, `write_str`, `MiriStdout`, which perform small filesystem, IO, libc, Miri-extern, or nondeterminism operations and return results to the caller.

## Dependencies
Direct dependencies include `use core::fmt::{self, Write};`, `use super::miri_extern;`.

## Integration points
Integration point is Miri tests that import `tests/utils` directly or through `mod utils`; these helpers abstract unstable Miri externs and platform APIs.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
