# Research: sources/rust/compiler/rustc_borrowck/src/prefixes.rs

## Purpose
This file implements prefix iteration for MIR places according to NLL prefix semantics. It supports borrowck initialization and assignment checks that need to examine owned prefixes of a place, optionally stopping at dereferences for shallow behavior.

## Important APIs/Data Structures
- `Prefixes<'tcx>` is an iterator over `PlaceRef<'tcx>` values from longest to shortest.
- `PrefixSet::All` traverses through all projections to the base local/static.
- `PrefixSet::Shallow` strips fields and similar projections but stops at any dereference.
- `MirBorrowckCtxt::prefixes` creates the iterator.

## Control Flow
The iterator keeps the next candidate `PlaceRef`. On each `next`, it inspects `last_projection`. Fields and `UnwrapUnsafeBinder` return the current place and enqueue the base. Indexing, downcasts, subslices, opaque casts, and constant indexing are skipped as non-prefix-returning projection details. Deref returns the current place and either stops (`Shallow`) or enqueues the deref base (`All`).

## Dependencies
The file depends only on MIR `PlaceRef`/`ProjectionElem` and the `MirBorrowckCtxt` type from `lib.rs`.

## Integration Points
`lib.rs` uses `prefixes` in partial-assignment initialization checks, especially to find the shortest uninitialized shallow prefix without crossing dereferences. This helps enforce current restrictions around partial initialization while preserving deref-specific diagnostics elsewhere.

## Risks
Prefix semantics are subtle and tied to NLL RFC rules. Incorrect treatment of projections could make assignments through fields or dereferences too permissive or too restrictive. Union handling is noted as a FIXME for fields, so precision around unions is intentionally limited.

## Test/Build Signals
Partial initialization tests, move/use-after-move tests involving fields and dereferences, and tests for assigning into struct fields are the strongest signals. Any MIR projection enum changes require updating this iterator to avoid missing new projection cases.
