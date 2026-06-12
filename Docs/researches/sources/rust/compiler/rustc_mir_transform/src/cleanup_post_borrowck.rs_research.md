# Research: sources/rust/compiler/rustc_mir_transform/src/cleanup_post_borrowck.rs

## Purpose
This required pass removes MIR artifacts that are useful for analysis and borrow checking but should not remain in runtime MIR. It also canonicalizes certain pointer coercions once borrow-check-specific distinctions are no longer needed.

## Important APIs/data structures
`CleanupPostBorrowck` implements `crate::MirPass`. It rewrites selected `StatementKind`s to `Nop`, converts `FalseEdge` and `FalseUnwind` terminators to `Goto`, clears `body.user_type_annotations`, and clears each `LocalDecl::user_ty`. It recognizes coverage marker kinds `BlockMarker` and `SpanMarker` and pointer coercions `ArrayToPointer` and `MutToConstPointer`.

## Control flow
The pass iterates all blocks with `as_mut_preserves_cfg`. For each statement it removes ascriptions, fake reads, fake borrows, obsolete coverage markers, and backward-incompatible drop hints. For pointer coercion casts that only mattered to borrowck, it changes the cast kind to `PtrToPtr`. For terminators it records whether CFG cache invalidation is needed, then converts false edges/unwinds to their real target as a normal `Goto`. After the scan it invalidates the CFG cache if needed and clears user type metadata.

## Dependencies
It depends on rustc MIR statement and terminator types, coverage statement kinds, type-adjustment `PointerCoercion`, and basic CFG cache invalidation APIs.

## Integration points
This pass marks the transition out of borrowck/analysis-oriented MIR. It runs after instrumentation that still needs coverage markers and before runtime MIR passes that should not see fake reads, user type ascriptions, or false edges.

## Risks
Removing coverage block/span markers too early would break coverage instrumentation, while removing them too late would leak analysis-only statements. The pass must invalidate CFG caches when terminator edges change, but only then. Pointer coercion normalization assumes later phases no longer need lifetime-sensitive coercion distinctions.

## Test/build signals
MIR validation after post-borrowck cleanup should show no `AscribeUserType`, `FakeRead`, fake-borrow assignments, false edges, false unwinds, or marker coverage statements. Tests around array-to-pointer and mut-to-const pointer coercions should continue to pass after the cast kind becomes `PtrToPtr`.
