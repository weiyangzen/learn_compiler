# Research: sources/rust/compiler/rustc_span/src/fatal_error.rs

## Purpose
`fatal_error.rs` provides a small sentinel type for aborting compiler control flow after a fatal diagnostic without treating it like an ordinary panic. It converts the sentinel unwind into `Result` form at controlled boundaries.

## Important APIs/Data Structures
- `FatalError` is a `Copy`, `Clone`, `Debug`, `must_use` marker returned when fatal compilation errors occur.
- `FatalErrorMarker` is re-exported from `rustc_data_structures` as the actual panic payload sentinel.
- `FatalError::raise(self) -> !` resumes unwinding with `FatalErrorMarker`.
- `catch_fatal_errors(f)` runs a closure and maps sentinel unwinds to `Err(FatalError)`.
- `Display` prints `fatal error`, and `Error` is implemented for integration with generic error paths.
- `impl !Send for FatalError` prevents `panic_any!(FatalError)` and avoids normal panic-handler backtrace behavior for fatal diagnostics.

## Control Flow
Fatal paths call `FatalError.raise()`, which invokes `std::panic::resume_unwind(Box::new(FatalErrorMarker))`. A boundary that wants to recover calls `catch_fatal_errors`, which wraps the closure in `AssertUnwindSafe`, catches panics, checks whether the payload is `FatalErrorMarker`, and returns `Err(FatalError)` only for that sentinel. Any other panic payload is rethrown.

## Dependencies
- `std::panic` supplies `catch_unwind`, `AssertUnwindSafe`, and `resume_unwind`.
- `rustc_data_structures::FatalErrorMarker` is the shared cross-crate unwind marker.
- `lib.rs` uses `FatalError` through `ErrorGuaranteed::raise_fatal` and source-file overflow paths.

## Integration Points
- Compiler diagnostics can use `FatalError` to stop compilation after emitting an error without printing a Rust panic backtrace.
- Top-level compiler drivers can catch fatal sentinel unwinds and turn them into controlled error exits.
- `ErrorGuaranteed` bridges "an error has already been emitted" with fatal termination through `raise_fatal`.

## Risks
- `catch_fatal_errors` must rethrow non-fatal panics; swallowing arbitrary panics would hide compiler bugs.
- `FatalError` itself is deliberately not `Send`; changing that can allow panic payload misuse and noisy backtraces.
- `AssertUnwindSafe` makes this suitable only for compiler abort boundaries that understand the unwind semantics.
- Code after `raise` is unreachable; callers must not rely on destructors outside normal unwind behavior.

## Test/Build Signals
- Panic-handling tests should confirm sentinel payloads become `Err(FatalError)` and ordinary panics still propagate.
- Fatal diagnostic integration tests should exit cleanly without ICE-style backtraces.
- Compile-time checks enforce the negative `Send` impl on nightly features.
