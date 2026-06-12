# Research: sources/rust/tests/ui/lint/forbid-macro-with-deny.rs

## Purpose
Exercises rustc lint behavior for `forbid_macro_with_deny` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![forbid(unsafe_code)]
- Declared Rust items include fn main.
- Macro expansion is part of the API surface being linted or used by an auxiliary crate.

## Control Flow
- Compiletest first applies directives such as revisions: forbid deny warn allow, [forbid] aux-build:forbid-macro.rs, [deny] aux-build:deny-macro.rs, [warn] aux-build:warn-macro.rs, [allow] aux-build:allow-macro.rs, [forbid] check-pass, [deny] check-pass.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- extern crate allow_macro
- extern crate deny_macro
- extern crate forbid_macro
- extern crate warn_macro
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Uses compiletest auxiliary-build support, so changes to companion crate names or exported symbols can affect this test.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: revisions: forbid deny warn allow, [forbid] aux-build:forbid-macro.rs, [deny] aux-build:deny-macro.rs, [warn] aux-build:warn-macro.rs, [allow] aux-build:allow-macro.rs, [forbid] check-pass, [deny] check-pass.
- Expected diagnostics include //[warn]~^ ERROR warn(unsafe_code) incompatible with previous forbid, //[warn]~| ERROR warn(unsafe_code) incompatible with previous forbid, //[allow]~^ ERROR allow(unsafe_code) incompatible with previous forbid, //[allow]~| ERROR allow(unsafe_code) incompatible with previous forbid.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
