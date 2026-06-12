# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_same_arms.rs

## Purpose
Finds match arms with identical guards and bodies and suggests merging patterns or removing redundant non-wildcard arms.

## Important APIs/Data Structures
Exports `check(cx, arms)`. `NormalizedPat` models patterns for overlap analysis, with variants for wildcards, structs, tuples, ORs, paths, literals, ranges, slices, and errors. `PatRange` tracks numeric range bounds. Helpers include `iter_matching_struct_fields`, `pat_contains_local`, `bindings_eq`, `is_wildcard_arm`, and `adjusted_arm_span`.

## Control Flow
The function normalizes every arm pattern, computes how far each pattern can move forward or backward without crossing overlapping patterns, and groups arms by hashed body. Equality uses `SpanlessEq` with a fallback that maps pattern-bound locals between arms and checks guards as well as bodies. Allowed or fulfilled lint expectations are removed from groups. Diagnostics either suggest removing earlier arms before a wildcard or merging patterns into a single arm.

## Dependencies
Uses `hash_expr`, `search_same`, lint allowance/fulfillment utilities, rustc pattern/type data, `DroplessArena`, `itertools`, non-exhaustive omitted pattern lint coordination, and source text extraction.

## Integration Points
Part of the match lint family under `MATCH_SAME_ARMS`. It also considers `NON_EXHAUSTIVE_OMITTED_PATTERNS` allowance when deciding whether wildcard-arm suggestions are appropriate.

## Risks
Pattern overlap analysis is approximate for some pattern combinations and treats unknown cases conservatively as overlapping. Negative integer patterns are not fully normalized. Suggestions are `MaybeIncorrect` because merging can interact with readability and cfg/source details.

## Test/Build Signals
Tests should cover identical bodies with different bindings, guards, overlapping and non-overlapping patterns, OR/range/slice/struct/tuple patterns, wildcard arms, allowed/expected lints, non-exhaustive cases, and adjusted comma spans.
