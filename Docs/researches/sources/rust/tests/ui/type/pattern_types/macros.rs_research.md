# Research: sources/rust/tests/ui/type/pattern_types/macros.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are pattern type constraints. Top-level comments frame the case as: `Check that pattern types do not affect existing macros.`; `They don't, because pattern types don't have surface syntax.`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 13.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ revisions: gated active`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: gated active`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 10 (``$t:ty` is followed by `is`, which is not allowed for `ty` fragments`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
