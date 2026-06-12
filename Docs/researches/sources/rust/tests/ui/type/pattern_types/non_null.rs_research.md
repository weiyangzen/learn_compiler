# Research: sources/rust/tests/ui/type/pattern_types/non_null.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are const generics or const contexts, pattern type constraints. Top-level comments frame the case as: `! Show that pattern-types non-null is the same as libstd's`.

## Important APIs/Data Structures
- Important declarations include `type NonNull` at line 11; `type Test` at line 14; `type Wide` at line 17; `const _` at line 19; `fn main` at line 21.
- Enabled unstable features include `pattern_type_macro`, `pattern_types`, `rustc_attrs`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_type_macro`, `pattern_types`, `rustc_attrs`; UI-test directives `@ normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"`, `@ only-64bit`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"`; `@ only-64bit`.
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 11 (`layout_of`); error at line 14 (`layout_of`); error at line 17 (`layout_of`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
