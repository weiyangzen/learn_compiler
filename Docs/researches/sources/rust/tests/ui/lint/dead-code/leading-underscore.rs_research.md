# Research: sources/rust/tests/ui/lint/dead-code/leading-underscore.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(dead_code)]
- Lint knobs referenced: lint dead_code
- Linkage/FFI attributes and extern surfaces: extern ABI C, link_name abort
- Declared Rust items include struct _Y, enum _Z, impl _Y, type _A, static _X, fn _foo, fn _bar, fn _qux, fn _abort, fn main.

## Control Flow
- Compiletest first applies directives such as run-pass.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: run-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
