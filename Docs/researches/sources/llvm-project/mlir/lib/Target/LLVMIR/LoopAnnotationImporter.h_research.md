# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/LoopAnnotationImporter.h

## Purpose

This header declares `LoopAnnotationImporter`, the helper used by LLVM IR module import to translate LLVM loop/access metadata into MLIR LLVM dialect attributes.

## Important APIs/data structures

- `LoopAnnotationImporter(ModuleImport &, OpBuilder &)` stores access to the owning import pipeline and builder.
- `translateLoopAnnotation` maps `llvm::MDNode` loop metadata to `LoopAnnotationAttr`.
- `translateAccessGroup` records mappings from LLVM access group metadata nodes to `AccessGroupAttr`.
- `lookupAccessGroupAttrs` resolves previously translated access group metadata.
- Internal maps cache `llvm::MDNode *` to `LoopAnnotationAttr` and `AccessGroupAttr`.

## Control Flow

The header exposes conversion entry points used by `ModuleImport`. It also provides private cache helpers: `lookupLoopMetadata` checks whether a loop node was already converted, and `mapLoopMetadata` inserts a new mapping with an assertion against duplicate insertion.

## Dependencies

It includes `LLVMDialect.h` for `LoopAnnotationAttr` and `AccessGroupAttr`, and `ModuleImport.h` for ownership and location/type conversion integration. It depends on LLVM metadata node types through declarations available from those headers.

## Integration Points

`ModuleImport` owns one `LoopAnnotationImporter` instance and delegates loop annotation and access group handling to it. The importer shares the module's `OpBuilder` and location conversion machinery, which keeps imported metadata consistent with the rest of the LLVM-to-MLIR import.

## Risks

The importer keeps pointer-keyed caches tied to the lifetime of the source LLVM module. It asserts on duplicate loop metadata mapping, so recursive conversion must use the cache lookup path correctly. Access group lookup fails if metadata was not preprocessed before operation import.

## Test/build signals

Header build coverage comes from `ModuleImport.cpp` and `LoopAnnotationImporter.cpp`. Tests should exercise metadata caching, repeated metadata references, access group lookup after preprocessing, and failure when lookup is attempted for an unregistered metadata node.
