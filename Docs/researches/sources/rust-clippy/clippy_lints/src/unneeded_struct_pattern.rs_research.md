# Research: sources/rust-clippy/clippy_lints/src/unneeded_struct_pattern.rs

## Purpose
Defines `UNNEEDED_STRUCT_PATTERN`, removing `{}` or `{ .. }` from patterns matching unit variants.

## Important APIs/Data Structures
`UnneededStructPattern` implements `check_pat`.

## Control Flow
The pass matches struct patterns with no fields resolving to enum variants, checks that the variant has no fields and is not applicable non-exhaustive, skips proc-macro-origin paths, then trims the path span to suggest deleting the bracket portion.

## Dependencies
Uses HIR pattern/path resolution, ADT variant metadata, proc-macro detection, span trimming, and `span_lint_and_sugg`.

## Integration Points
Registered as a late pattern lint.

## Risks
Non-exhaustive variants must not be rewritten because `{ .. }` may be required by visibility/exhaustiveness rules.

## Test/Build Signals
Test `None {}` and `None { .. }`, tuple/unit variants, non-exhaustive variants, struct variants with fields, proc macros, and machine-applicable bracket removal.
