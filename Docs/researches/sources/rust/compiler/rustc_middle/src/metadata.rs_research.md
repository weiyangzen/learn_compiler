# Research: sources/rust/compiler/rustc_middle/src/metadata.rs

## Purpose
This file defines compact metadata records used to describe exported module children and reexports across crate boundaries for name resolution.

## Important APIs/Data Structures
`Reexport` records simplified import kinds: `Single`, `Glob`, `ExternCrate`, `MacroUse`, and `MacroExport`. `Reexport::id` returns a `DefId` only for variants backed by a concrete item. `ModChild` stores an exported module child identifier, its resolution result, visibility, and a reexport chain. `AmbigModChild` pairs two `ModChild` entries when metadata must represent ambiguity.

## Control Flow
The only executable control flow is `Reexport::id`, which matches variants and returns `Some(DefId)` for item-backed reexports or `None` for macro-use/export marker variants.

## Dependencies
The file depends on `rustc_hir::def::Res` for resolution results, `rustc_span::{Ident, DefId}` for identity, `crate::ty::Visibility` for visibility, `SmallVec` for compact reexport chains, and rustc encoding/stable-hashing derives for metadata serialization.

## Integration Points
Crate metadata encoders and decoders use these structures to reconstruct enough of module exports for downstream name resolution. `ModChild::reexport_chain` connects a visible child to the import items through which it was exposed, while its `res` and `vis` fields describe the reexport item itself.

## Risks
The comments state that bindings are not recreated entirely precisely, so future macro 2.0 or resolution semantics may require additional data. Confusing the reexport item with the target item would corrupt diagnostics or visibility checks. Ambiguity handling requires both child entries to be preserved.

## Test/Build Signals
Serialization derives provide build-time checks for metadata compatibility. Cross-crate name-resolution tests involving private imports, glob reexports, extern crate reexports, macro-use, macro-export, and ambiguous module children are the primary behavioral signals.
