# Research: sources/rust/tests/ui/lint/crate_level_only_lint.rs

## Purpose
Exercises rustc lint behavior for `crate_level_only_lint` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(uncommon_codepoints, unused_attributes)], #![allow(uncommon_codepoints)]
- Declared Rust items include const BAR, fn main, mod foo.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR allow(uncommon_codepoints) is ignored unless specified at crate level [unused_attributes], expected diagnostic: ^ ERROR allow(uncommon_codepoints) is ignored unless specified at crate level [unused_attributes], expected diagnostic: ^ ERROR allow(uncommon_codepoints) is ignored unless specified at crate level [unused_attributes].
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR allow(uncommon_codepoints) is ignored unless specified at crate level [unused_attributes], expected ^ ERROR allow(uncommon_codepoints) is ignored unless specified at crate level [unused_attributes], expected ^ ERROR allow(uncommon_codepoints) is ignored unless specified at crate level [unused_attributes].
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
