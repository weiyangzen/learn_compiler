# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/LoopAnnotationImporter.cpp

## Purpose

This file imports LLVM `llvm.loop` and `llvm.access.group` metadata into MLIR LLVM dialect loop annotation and access group attributes. It is the LLVM IR import counterpart to loop annotation export.

## Important APIs/data structures

- `LoopMetadataConversion` is a per-metadata-node conversion helper.
- `LoopAnnotationImporter::translateLoopAnnotation` converts an `llvm::MDNode` into `LoopAnnotationAttr`.
- `LoopAnnotationImporter::translateAccessGroup` converts access group metadata into `AccessGroupAttr` mappings.
- `lookupAccessGroupAttrs` retrieves imported access group attributes for a metadata node or metadata list.
- Supported loop sub-attributes include vectorize, interleave, unroll, unroll-and-jam, LICM, distribute, pipeline, peeled, unswitch, mustprogress, isvectorized, source locations, and parallel accesses.

## Control Flow

`LoopMetadataConversion::initConversionState` validates that a loop metadata node is self-referential and then partitions operands into debug locations and named property nodes. Each `lookup*` helper removes a named property from `propertyMap`, validates its shape, and returns an MLIR attribute or failure. Sub-converters assemble typed MLIR loop option attributes only when at least one child is present. After known properties are consumed, any leftover property name is reported as unknown and the whole annotation is dropped. Start and end locations are imported from up to two `DILocation` operands.

`translateLoopAnnotation` caches conversions by source `MDNode` to avoid repeated work and support follow-up metadata references. `translateAccessGroup` validates empty distinct nodes and stores generated `AccessGroupAttr` values for later lookup by loop and memory metadata import.

## Dependencies

The file depends on `LoopAnnotationImporter.h`, LLVM constants/metadata classes, MLIR LLVM dialect attributes, and `ModuleImport` for debug-location translation. It also depends on the access group and loop annotation attribute definitions from the LLVM dialect.

## Integration Points

`ModuleImport` calls this importer while pre-processing metadata and when converting loop annotation attributes on imported branch operations. Imported access groups are also used by memory operations and by loop `parallel_accesses` metadata. The importer is owned by `ModuleImport`.

## Risks

Unknown loop annotation properties cause the entire loop annotation to be dropped after warnings. Duplicate property names, malformed node shapes, non-i32 integer payloads, non-distinct access groups, and loop metadata with more than two locations all produce failure or dropped metadata. Follow-up metadata recursively imports nested loop annotations, so cycles or unsupported nested properties can degrade conversion.

## Test/build signals

Tests should import LLVM IR containing every supported loop metadata form, malformed metadata diagnostics, unknown-property dropping, follow-up metadata, parallel access groups, access group lists, and source start/end locations. Round-trip tests with `LoopAnnotationTranslation.cpp` are particularly valuable.
