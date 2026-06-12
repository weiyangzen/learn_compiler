# Research: sources/rust/tests/ui/lint/forbid-always-trumps-cli.rs

## Purpose
Exercises rustc lint behavior for `forbid_always_trumps_cli` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as revisions: forbid-first-group allow-first-group forbid-first-lint allow-first-lint forbid-first-mix1 allow-first-mix1 forbid-fi..., [forbid-first-group] compile-flags: -F unused -A unused, [allow-first-group] compile-flags: -A unused -F unused, [forbid-first-lint] compile-flags: -F unused_variables -A unused_variables, [allow-first-lint] compile-flags: -A unused_variables -F unused_variables, [forbid-first-mix1] compile-flags: -F unused -A unused_variables, [allow-first-mix1] compile-flags: -A unused_variables -F unused, [forbid-first-mix2] compile-flags: -F unused_variables -A unused.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: revisions: forbid-first-group allow-first-group forbid-first-lint allow-first-lint forbid-first-mix1 allow-first-mix1..., [forbid-first-group] compile-flags: -F unused -A unused, [allow-first-group] compile-flags: -A unused -F unused, [forbid-first-lint] compile-flags: -F unused_variables -A unused_variables, [allow-first-lint] compile-flags: -A unused_variables -F unused_variables, [forbid-first-mix1] compile-flags: -F unused -A unused_variables, [allow-first-mix1] compile-flags: -A unused_variables -F unused, [forbid-first-mix2] compile-flags: -F unused_variables -A unused, [allow-first-mix2] compile-flags: -A unused -F unused_variables.
- Expected diagnostics include expected ^ ERROR unused variable: `x`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
