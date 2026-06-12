# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/rest_pat_in_fully_bound_struct.rs

## Purpose
Warns when a struct pattern names every field but still includes `..`, making the rest pattern redundant and potentially hiding future-field intent.

## Important APIs/Data Structures
Exports `check(cx, pat)` for pattern callbacks.

## Control Flow
For each pattern, it looks for struct patterns with `..`, resolves the ADT variant, compares the number of explicitly bound fields with the variant field count, and suggests removing the rest marker when fully bound.

## Dependencies
Uses HIR `PatKind`/`QPath`, rustc type information for ADT variants, diagnostic builders, and `REST_PAT_IN_FULLY_BOUND_STRUCTS`.

## Integration Points
Called from `Matches::check_pat`, so it applies to all patterns seen by the late lint pass, not only match arms.

## Risks
Field-count logic must respect tuple variants, non-struct patterns, macro spans, and future rustc HIR representation changes. Restriction-level lint may be noisy in code intentionally signaling forward compatibility.

## Test/Build Signals
UI tests should cover single-field and multi-field structs, tuple structs, enum struct variants, partial bindings, macro-generated patterns, and suggestion applicability.
