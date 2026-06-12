# Research: sources/rust/src/tools/miri/tests/panic/function_calls/exported_symbol_good_unwind.rs

## Purpose

Miri panic/diagnostic test for exported_symbol_good_unwind.rs. It intentionally triggers a panic, validation failure, or UB-adjacent panic path so stderr normalization and panic reporting stay stable.

## Important APIs/Data Structures

- Important local functions: `good_unwind_rust`, `main`, `good_unwind_c`, `good_unwind_rust_call`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Local functions visible in this file: `good_unwind_rust`, `main`, `good_unwind_c`, `good_unwind_rust_call`.

## Dependencies

- Rust imports include `use std::panic`.
- Relies on compiletest stderr baselines and Miri panic/UB diagnostics rather than normal successful program output.

## Integration Points

- Integrated as a Miri panic test where expected stderr is part of the contract; normalization directives keep paths, line numbers, and host details stable.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.

## Test/Build Signals

- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/panic/function_calls/exported_symbol_good_unwind.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/panic/function_calls/exported_symbol_good_unwind.stderr`.
- The file is expected to fail or panic in a controlled way rather than complete silently.
- In-file validation points include `// found in this form" errors works without `-C prefer-dynamic` (`panic!` calls foreign function`; `panic!();`; `panic!();`; `panic!();`.
