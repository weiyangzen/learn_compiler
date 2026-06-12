# Research: sources/rust/src/tools/clippy/tests/ui/self_assignment.rs
## Purpose
- This source is a focused Clippy UI coverage for `self_assignment`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 14 expects `self_assignment` near `a = a;`; line 17 expects `self_assignment` near `*b = *b;`; line 20 expects `self_assignment` near `s = s;`; line 23 expects `self_assignment` near `s.a = s.a;`.

## Important APIs/Data Structures
- Primary lint surface: `self_assignment`.
- Suppressed helper lints: `useless_vec`, `needless_pass_by_ref_mut`, `mixed_read_write_in_expression`.
- Defined functions, types, constants, or macros include `positives`, `negatives_not_equal`, `negatives_side_effects`, `next`, `main`, `S`.
- Important APIs and operations exercised include `positives`, `negatives_not_equal`, `dbg!`, `negatives_side_effects`, `next`, `main`.

## Control Flow
- Top-level flow is organized around ``positives`, `negatives_not_equal`, `negatives_side_effects`, `next`, `S`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``self_assignment``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 11 `//~` expectation marker(s) for `self_assignment`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

