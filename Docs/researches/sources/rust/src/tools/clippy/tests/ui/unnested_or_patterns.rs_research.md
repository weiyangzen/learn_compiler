# Research: sources/rust/src/tools/clippy/tests/ui/unnested_or_patterns.rs

## Purpose
Clippy UI regression fixture for `unnested_or_patterns` with supporting coverage for `cognitive_complexity`, `match_ref_pats`, `upper_case_acronyms`. The file is 96 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnested_or_patterns`, `cognitive_complexity`, `match_ref_pats`, `upper_case_acronyms`, `needless_ifs`, `manual_range_patterns`, `msrv`, `unreachable_patterns`, `irrefutable_let_patterns`, `unused`.
- Crate attributes/directives include: `feature(box_patterns)`, `warn(clippy::unnested_or_patterns)`, `allow(unreachable_patterns, irrefutable_let_patterns, unused)`.
- Functions: `main`, `msrv_1_52`, `msrv_1_53`, `or_in_local`, `or_in_param`, `issue15219`.
- Types and traits: `S`, `TS`, `Foo`.
- Modules/macros: `issue9952`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `msrv_1_52`, `msrv_1_53`, `or_in_local`, `or_in_param`, `issue15219` isolate individual cases; modules `issue9952` group issue regressions or special environments.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- MSRV-gated cases require stable version thresholds in the lint implementation.

## Test/build signals
- Expected diagnostics are encoded with 21 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
