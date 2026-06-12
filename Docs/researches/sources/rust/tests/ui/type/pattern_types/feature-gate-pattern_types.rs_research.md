# Research: sources/rust/tests/ui/type/pattern_types/feature-gate-pattern_types.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are pattern type constraints.

## Important APIs/Data Structures
- Important declarations include `type NonNullU32` at line 5; `type Percent` at line 7; `type Negative` at line 9; `type Positive` at line 11; `type Always` at line 13.

## Control Flow
The file is mostly item-level declarations; compilation of those items is the test stimulus. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; UI-test directives `@ compile-flags: -Zno-analysis`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ compile-flags: -Zno-analysis`.
- Inline diagnostic signal: error=6.
- Representative annotations: error at line 6 (`use of unstable library feature `pattern_type_macro``); error at line 8 (`use of unstable library feature `pattern_type_macro``); error at line 10 (`use of unstable library feature `pattern_type_macro``); error at line 12 (`use of unstable library feature `pattern_type_macro``); error at line 14 (`use of unstable library feature `pattern_type_macro``); error at line 15 (`pattern not supported in pattern types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
