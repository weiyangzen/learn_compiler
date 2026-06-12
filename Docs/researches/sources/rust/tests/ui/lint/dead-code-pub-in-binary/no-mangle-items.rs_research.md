# Research: sources/rust/tests/ui/lint/dead-code-pub-in-binary/no-mangle-items.rs

## Purpose
Exercises the `dead_code` and `unused_pub` behavior for public items in binary crates, including allow/deny interactions and exported-item exceptions. This source is a unused-pub/dead-code interaction lint test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(dead_code)], #![deny(dead_code_pub_in_binary)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include fn pub_fn_no_mangle, fn unused_pub_fn, fn unused_priv_fn_no_mangle, fn unused_priv_fn, fn main.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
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
- Expected diagnostics include expected ERROR function `unused_pub_fn` is never used, expected ERROR function `unused_priv_fn` is never used.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
