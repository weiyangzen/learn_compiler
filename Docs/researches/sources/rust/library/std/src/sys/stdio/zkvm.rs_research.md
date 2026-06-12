# Research: sources/rust/library/std/src/sys/stdio/zkvm.rs

## Purpose
`zkvm.rs` supplies a minimal standard I/O backend for zkVM targets. It has inert stdin/stdout/stderr implementations and no panic output channel, matching an execution environment without conventional host file descriptors.

## Important APIs/Data Structures
- `Stdin`, `Stdout`, and `Stderr` are zero-sized handle types with `new()` constructors.
- `impl io::Read for Stdin` always returns `Ok(0)`.
- `impl io::Write for Stdout` and `Stderr` accept bytes by returning `Ok(buf.len())` and make `flush()` a no-op.
- `STDIN_BUF_SIZE` uses `crate::sys::io::DEFAULT_BUF_SIZE`.
- `panic_output()` returns `None`.

## Control Flow
Reads immediately signal EOF. Writes do not forward bytes anywhere; they only acknowledge the caller's byte count. Panic output is unavailable, so panic formatting must fall back to whatever higher-level behavior exists for a target with no output sink.

## Dependencies
- `crate::io::{Read, Write}` traits.
- `crate::sys::io::DEFAULT_BUF_SIZE` for the advertised stdin buffer size.

## Integration Points
- Selected by the zkVM platform configuration as the stdio backend.
- Higher-level `std::io::{stdin, stdout, stderr}` wrappers rely on these types for basic trait conformance.

## Risks
- Silent write success can hide diagnostics loss in tests and panic paths.
- `Stdin::read` always returning EOF means code expecting interactive input must handle empty input.
- `is_ebadf()` always returning true is intentionally coarse but may collapse distinct errors if real I/O is later added.

## Test/Build Signals
- zkVM builds should confirm no unavailable OS I/O symbols are referenced.
- Unit tests can assert reads return zero, writes return full length, and panic output is `None`.
