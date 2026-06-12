# Research: sources/rust/tests/ui/lint/deny-inside-forbid-ignored.rs

## Purpose
Exercises rustc lint behavior for `deny_inside_forbid_ignored` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Lint knobs referenced: lint warnings
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as revisions: source_only cli_forbid cli_forbid_warnings, [cli_forbid] compile-flags: -F unsafe_code, [cli_forbid_warnings] compile-flags: -F warnings, expected diagnostic: ^ ERROR allow(unsafe_code) incompatible with previous forbid, expected diagnostic: | ERROR allow(unsafe_code) incompatible with previous forbid, expected diagnostic: ^ ERROR usage of an `unsafe` block.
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
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: revisions: source_only cli_forbid cli_forbid_warnings, [cli_forbid] compile-flags: -F unsafe_code, [cli_forbid_warnings] compile-flags: -F warnings.
- Expected diagnostics include expected ^ ERROR allow(unsafe_code) incompatible with previous forbid, expected | ERROR allow(unsafe_code) incompatible with previous forbid, expected ^ ERROR usage of an `unsafe` block.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
