# Research: sources/rust/src/tools/clippy/tests/ui/range_unfixable.rs
## Purpose
- This source is a focused Clippy UI coverage for `range_zip_with_len`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 9 expects `range_zip_with_len` near `let v2: Vec<u64> = vec![4, 5];`.

## Important APIs/Data Structures
- Primary lint surface: `range_zip_with_len`.
- Suppressed helper lints: `useless_vec`.
- Defined functions, types, constants, or macros include `main`.
- Important APIs and operations exercised include `main`, `filter`, `v1.iter`, `zip`, `v1.len`, `for_each`.

## Control Flow
- Constructs range expressions, iterator chains, loops, and boundary comparisons to separate lintable range idioms from acceptable edge cases.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- The fixture documents cases where an automatic fix is not expected; making the lint machine-applicable would change the test contract.
- Expected behavior is tied to ``range_zip_with_len``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 1 `//~` expectation marker(s) for `range_zip_with_len`.
- UI directives present: `//@no-rustfix`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

