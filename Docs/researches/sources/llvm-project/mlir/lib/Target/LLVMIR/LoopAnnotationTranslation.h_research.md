# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/LoopAnnotationTranslation.h

## Purpose

This header declares `LoopAnnotationTranslation`, the helper used by MLIR-to-LLVM IR export to translate MLIR LLVM dialect loop/access attributes into LLVM metadata nodes.

## Important APIs/data structures

- `LoopAnnotationTranslation(ModuleTranslation &, llvm::Module &)` binds the helper to an export pipeline and destination LLVM module.
- `translateLoopAnnotation` maps `LoopAnnotationAttr` to `llvm::MDNode *`.
- `getAccessGroup` maps one `AccessGroupAttr` to a distinct metadata node.
- `getAccessGroups` maps an `AccessGroupOpInterface` to one metadata node, a metadata list, or null.
- Internal dense maps cache loop metadata and access group metadata.

## Control Flow

The public methods are implemented in the `.cpp` file. The header defines private cache helpers that look up and insert loop metadata mappings, asserting that a loop annotation attribute is not mapped twice.

## Dependencies

It includes `LLVMDialect.h` for loop/access attributes and interfaces, and `ModuleTranslation.h` for export integration. It depends on LLVM module and metadata types through those declarations.

## Integration Points

`ModuleTranslation` owns or uses this class when attaching metadata to exported LLVM branch and memory instructions. It is paired conceptually with `LoopAnnotationImporter`, which performs the reverse conversion.

## Risks

The cache keys are MLIR `Attribute` values, so semantically identical but non-uniqued attribute changes would affect reuse. Access group metadata is created lazily; callers must consistently use `getAccessGroup`/`getAccessGroups` instead of constructing nodes themselves to preserve sharing.

## Test/build signals

Header coverage comes from translation implementation builds. Behavioral tests should verify metadata caching, repeated annotation reuse, distinct access group creation, and null return for operations without access groups.
