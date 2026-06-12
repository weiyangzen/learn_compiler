# Research: sources/rust/src/tools/clippy/tests/ui/precedence_bits.rs
## Purpose
- This source is a focused Clippy UI coverage for `precedence_bits`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 29 expects `precedence_bits` near `0x0F00 & 0x00F0 << 4;`; line 31 expects `precedence_bits` near `0x0F00 & 0xF000 >> 4;`; line 33 expects `precedence_bits` near `0x0F00 << 1 ^ 3;`; line 35 expects `precedence_bits` near `0x0F00 << 1 | 2;`.

## Important APIs/Data Structures
- Primary lint surface: `precedence_bits`.
- Suppressed helper lints: `no_effect`, `unnecessary_operation`, `precedence`, `identity_op`, `eq_op`.
- Defined functions, types, constants, or macros include `main`, `trip`.
- Important APIs and operations exercised include `println!`, `zero`, `main`, `trip!`.

## Control Flow
- Top-level flow is organized around ``trip`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``precedence_bits``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 4 `//~` expectation marker(s) for `precedence_bits`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

