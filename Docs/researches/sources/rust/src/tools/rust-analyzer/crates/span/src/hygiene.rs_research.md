# Research: sources/rust/src/tools/rust-analyzer/crates/span/src/hygiene.rs

## Purpose
This file models macro hygiene syntax contexts. It tracks macro expansion marks, transparency, edition roots, and normalized contexts used for name resolution.

## Important APIs and Data Structures
`SyntaxContext` is either a salsa-interned context or a raw fallback ID without the `salsa` feature. `SyntaxContextData` stores outer expansion, transparency, edition, parent, and cached normalized contexts. `Transparency` has `Transparent`, `SemiOpaque`, and `Opaque`.

## Control Flow
With salsa enabled, `SyntaxContext::new` interns context data and computes cached opaque and opaque-and-semiopaque contexts. Accessors retrieve expansion, transparency, edition, parent, and normalized forms from salsa. Root contexts are encoded near `salsa::Id::MAX_U32` by edition. Mark iterators walk parents from innermost to root.

## Dependencies
It depends on local `Edition` and `MacroCallId`, optional `salsa` plumbing, and standard formatting.

## Integration Points
Macro expansion and name resolution use syntax contexts to decide whether identifiers resolve at call site or definition site. `Span` includes `SyntaxContext`, so hygiene information travels with source ranges.

## Risks
Root encoding must stay aligned with salsa ID limits. The `FIXME` notes that root contexts do not encode crate ID. Transparency semantics are subtle and changing normalization can alter macro resolution.

## Test/Build Signals
Compile-time assertions mirror salsa max ID when the feature is enabled. Practical validation comes from macro expansion/name-resolution tests elsewhere and from span formatting/debug output remaining stable.
