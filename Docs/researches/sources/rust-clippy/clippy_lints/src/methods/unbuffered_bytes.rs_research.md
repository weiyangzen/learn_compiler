# Research: sources/rust-clippy/clippy_lints/src/methods/unbuffered_bytes.rs

## Purpose
Warns when `.bytes()` is called on an unbuffered `Read` implementor.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, taking the call expression and receiver.

## Control Flow
The check verifies that the method belongs to `IoRead`, obtains the `IoBufRead` diagnostic item, and checks that the adjusted receiver type does not implement `BufRead`. It then emits help recommending `BufReader`.

## Dependencies
Uses type-based method resolution, diagnostic items, trait implementation checks, and `span_lint_and_help`.

## Integration Points
Emits `UNBUFFERED_BYTES` for `.bytes()` method candidates.

## Risks
Some `Read` implementors may be memory-backed or otherwise cheap despite not implementing `BufRead`, so the lint is performance guidance rather than semantic correction.

## Test/Build Signals
Tests should include plain `File`, `BufReader`, in-memory readers if relevant, custom `Read` types, and trait-method resolution.
