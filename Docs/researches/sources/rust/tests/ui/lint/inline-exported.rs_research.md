# Research: sources/rust/tests/ui/lint/inline-exported.rs

## Purpose
Exercises rustc lint behavior for `inline_exported` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "lib"], #![feature(linkage)], #![deny(unused_attributes)]
- Declared Rust items include fn no_mangle, fn export_name, fn external_linkage, fn normal, fn internal_linkage.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR: `#[inline]` is ignored on externally exported functions, expected diagnostic: ^ ERROR: `#[inline]` is ignored on externally exported functions, expected diagnostic: ^ ERROR: `#[inline]` is ignored on externally exported functions.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR: `#[inline]` is ignored on externally exported functions, expected ^ ERROR: `#[inline]` is ignored on externally exported functions, expected ^ ERROR: `#[inline]` is ignored on externally exported functions.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
