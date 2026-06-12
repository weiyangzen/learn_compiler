# Research: sources/rust/src/tools/clippy/tests/ui/precedence.rs
## Purpose
- This source is a focused Clippy UI coverage for `precedence`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 22 expects `precedence` near `1 << 2 + 3;`; line 24 expects `precedence` near `1 + 2 << 3;`; line 26 expects `precedence` near `4 >> 1 + 1;`; line 28 expects `precedence` near `1 + 3 >> 2;`.

## Important APIs/Data Structures
- Primary lint surface: `precedence`.
- Suppressed helper lints: `no_effect`, `unnecessary_operation`, `clone_on_copy`, `identity_op`, `eq_op`.
- Defined functions, types, constants, or macros include `main`, `clone`, `closure_method_call`, `W`, `trip`.
- Important APIs and operations exercised include `println!`, `zero`, `main`, `trip!`, `W`, `clone`, `closure_method_call`, `assert!`, `matches!`, `f`.

## Control Flow
- Top-level flow is organized around ``clone`, `closure_method_call`, `W`, `trip`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``precedence``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 9 `//~` expectation marker(s) for `precedence`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

