# Research: sources/rust/tests/ui/lint/cli-lint-override.rs

## Purpose
Exercises rustc lint behavior for `cli_lint_override` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn foo, fn main.

## Control Flow
- Compiletest first applies directives such as revisions: warn_deny forbid_warn force_warn_deny, [warn_deny] compile-flags: --warn missing_abi --deny missing_abi, [forbid_warn] compile-flags: --warn missing_abi --forbid missing_abi, [force_warn_deny] compile-flags: --force-warn missing_abi --allow missing_abi, [force_warn_deny] check-pass.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: revisions: warn_deny forbid_warn force_warn_deny, [warn_deny] compile-flags: --warn missing_abi --deny missing_abi, [forbid_warn] compile-flags: --warn missing_abi --forbid missing_abi, [force_warn_deny] compile-flags: --force-warn missing_abi --allow missing_abi, [force_warn_deny] check-pass.
- Expected diagnostics include //[warn_deny]~^ ERROR `extern` declarations without an explicit ABI are deprecated, //[forbid_warn]~^^ ERROR `extern` declarations without an explicit ABI are deprecated.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
