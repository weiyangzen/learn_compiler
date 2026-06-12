# Research: sources/rust/src/tools/clippy/clippy_lints/src/unneeded_struct_pattern.rs

## Purpose
This lint detects struct-pattern syntax used to match unit enum variants, such as `None { .. }`, where the braces are unnecessary.

## Important APIs/Data Structures
The pass is `UnneededStructPattern`. `check_pat` inspects `PatKind::Struct` patterns with no fields.

## Control Flow
The helper skips macro expansions, resolves the pattern path to a variant, retrieves the parent enum and variant metadata, verifies the variant has a constructor and no fields, rejects active non-exhaustive field lists and proc-macro origins, trims the path prefix from the pattern span, and suggests removing the remaining braces/pattern suffix.

## Dependencies
It depends on HIR pattern resolution, rustc ADT variant metadata, non-exhaustive checks, proc-macro span filtering, span trimming, and Clippy suggestions.

## Integration Points
This standalone `LateLintPass` runs on patterns and targets source syntax after type resolution.

## Risks
Non-exhaustive handling is important because `{ .. }` can be semantically required for non-exhaustive variants. Span trimming must correctly isolate only the brace syntax.

## Test/Build Signals
Tests should cover unit variants with `{}` and `{ .. }`, tuple/struct variants skipped, non-exhaustive variants, macro/proc-macro spans, and imported variant paths. Build risk is low to moderate around variant metadata APIs.
