# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/prototype.rs

## Purpose
Parses `#[custom_mir(...)]`, an internal function-prototype attribute selecting MIR dialect and optional phase for custom MIR bodies.

## Important APIs/data structures
`CustomMirParser` implements `SingleAttributeParser` and emits `AttributeKind::CustomMir(MirDialect, Option<MirPhase>)`. Helpers `extract_value`, `parse_dialect`, `parse_phase`, and `check_custom_mir` validate fields and compatibility.

## Control flow
Conversion requires list form with `dialect = "..."` and optional `phase = "..."`. It rejects duplicate keys and unknown keys, parses dialect values `analysis`, `built`, `runtime`, parses phases `initial`, `post_cleanup`, `optimized`, then enforces that phase requires dialect, `analysis` cannot use optimized, and `built` cannot specify a phase.

## Dependencies
Uses `MirDialect`, `MirPhase`, parser name-value helpers, and `session_diagnostics` custom-MIR errors.

## Integration points
Custom MIR tests and compiler internals consume the parsed dialect/phase to interpret function bodies.

## Risks
The parser uses a `failed` accumulator to report multiple errors before returning `None`; missed updates can accidentally emit invalid attributes.

## Test/build signals
Cover valid dialects/phases, omitted phase, missing dialect with phase, duplicate keys, unknown values, incompatible dialect-phase pairs, and non-function target rejection.
