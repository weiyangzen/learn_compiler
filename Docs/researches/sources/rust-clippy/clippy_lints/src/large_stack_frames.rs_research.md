# Research: sources/rust-clippy/clippy_lints/src/large_stack_frames.rs

## Purpose
`large_stack_frames.rs` implements `LARGE_STACK_FRAMES`. It estimates whole-function stack frame size by summing MIR local layouts and reports functions, methods, or closures above the configured stack threshold.

## Important APIs/data structures
`LargeStackFrames` stores `maximum_allowed_size` and `allow_large_stack_frames_in_tests`. `Space` represents either a concrete byte count or overflow and implements display/pluralization plus checked addition.

## Control flow
`check_fn` skips functions with unsatisfiable predicates, obtains optimized MIR, computes layouts for all MIR locals, folds sizes into a `Space` frame estimate, and compares it to the threshold. It chooses a focused span for function names, methods, or closures, optionally skips tests, and labels the largest local contribution when source text and syntax context match. Macro-generated functions are reported at callsite, with special handling for test-harness entrypoints and external macros.

## Dependencies
The lint depends on MIR access, type layout queries, typing environments, function-kind HIR data, source text extraction, test detection, entrypoint detection, and diagnostics.

## Integration points
`lib.rs` registers `LargeStackFrames::new(conf)` as a late pass. It is broader than `large_stack_arrays` because it includes arguments, returns, user locals, and compiler temporaries.

## Risks
The estimate can differ substantially from final optimized stack use, especially in release mode. MIR layout access may fail for some locals. Macro-generated spans require careful context handling to avoid noisy diagnostics.

## Test/build signals
Tests should cover large locals, aggregate large frames below per-array threshold, closures, methods, tests configuration, macro-generated functions, unsatisfiable predicates, overflow handling, and largest-local labels. Build risks include MIR local and layout APIs.
