# Research: sources/rust/tests/ui/lint/improper-ctypes/allow-phantomdata-in-ffi.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![forbid(improper_ctypes)], #![allow(dead_code)]
- Lint knobs referenced: lint dead_code, lint improper_ctypes
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include struct Foo, struct ZeroSizeWithPhantomData, struct Bar, fn bar, fn main.

## Control Flow
- Compiletest first applies directives such as run-pass.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: run-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
