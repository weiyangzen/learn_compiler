# Research: sources/rust/src/librustdoc/passes/strip_private.rs

## Purpose
This pass removes private items from documentation output and implies private import stripping. It targets items that cannot be seen externally when normal public documentation is generated.

## Important APIs/Data Structures
`STRIP_PRIVATE` is the pass descriptor. The pass uses shared `Stripper`, `ImportStripper`, and `ImplStripper` utilities plus an `ItemIdSet` of retained nodes.

## Control Flow
`strip_private` first creates a retained set and determines whether JSON output is being generated. It runs the shared `Stripper` to remove or mark private items while collecting retained item ids, then immediately runs `ImportStripper` over that result. Finally it runs `ImplStripper` with the retained set to discard impls whose target type, trait, or trait generic references were stripped.

## Dependencies
The pass depends on clean crate/item ids, `DocContext`, `DocFolder`, and utilities from `stripper.rs`.

## Integration Points
It is conditionally included in the default rustdoc pass schedule when `--document-private-items` is not set. It feeds later passes a public-facing clean crate.

## Risks
The pass is only as correct as effective visibility data in `cx.cache.effective_visibilities`. JSON output has different reachability requirements because non-exported items can be part of public API type structure.

## Test/Build Signals
No local tests are defined. Expected coverage comes from rustdoc public/private output tests, JSON output tests, and build coverage for pass wiring.
