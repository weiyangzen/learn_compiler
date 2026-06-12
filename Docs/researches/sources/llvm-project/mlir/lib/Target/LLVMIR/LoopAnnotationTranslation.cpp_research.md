# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/LoopAnnotationTranslation.cpp

## Purpose

This file exports MLIR LLVM dialect loop annotations and access groups to LLVM IR metadata. It translates `LoopAnnotationAttr` trees to self-referential `llvm.loop` metadata nodes and creates `llvm.access.group` metadata for memory operations and loop parallel access lists.

## Important APIs/data structures

- `LoopAnnotationConversion` is a per-attribute conversion helper.
- `LoopAnnotationTranslation::translateLoopAnnotation` converts `LoopAnnotationAttr` to `llvm::MDNode`.
- `getAccessGroup` creates or reuses distinct empty `MDNode`s for `AccessGroupAttr`.
- `getAccessGroups` converts an `AccessGroupOpInterface`'s access group array to a single metadata node or metadata list.
- Supported metadata names mirror the importer: vectorize, interleave, unroll, unroll-and-jam, LICM, distribute, pipeline, peeled, unswitch, disable_nonforced, mustprogress, isvectorized, follow-ups, locations, and parallel accesses.

## Control Flow

`LoopAnnotationConversion::convert` starts by reserving operand zero with a temporary node so the final loop metadata can self-reference. It then emits optional start/end locations, top-level boolean/unit metadata, sub-option metadata, and parallel access metadata. Follow-up loop annotations are recursively translated through `LoopAnnotationTranslation`, enabling nested metadata reuse. After creating the final `MDNode`, operand zero is replaced with the node itself.

`translateLoopAnnotation` first checks its cache, converts on miss, then stores the result. `getAccessGroup` creates a distinct empty node on first use of each `AccessGroupAttr`; `getAccessGroups` returns `nullptr` for absent access groups, a single node for one group, or a list node for multiple groups.

## Dependencies

The file depends on `LoopAnnotationTranslation.h`, LLVM debug info metadata, MLIR LLVM dialect attributes/interfaces, and `ModuleTranslation` for debug-info and location export. It uses LLVM metadata construction APIs heavily.

## Integration Points

`ModuleTranslation` uses this helper when exporting loop annotation attributes on branch/latch operations and access group interfaces on memory operations. The output metadata is attached to LLVM instructions and must be understood by LLVM optimization passes.

## Risks

Location export only emits metadata for `FusedLoc` values carrying `DILocalScopeAttr`; other location forms are silently skipped. Follow-up annotation recursion relies on caching to prevent duplicate metadata but cache insertion happens after conversion, so unusual recursive attribute graphs require care. Boolean fields such as vectorize/distribute disable use negated LLVM encodings that must remain paired with importer behavior.

## Test/build signals

Tests should export each supported loop option, source locations, access group lists, follow-up annotations, and empty/absent access groups. Round-trip tests with the importer should verify metadata spelling, boolean negation semantics, and self-referential loop node structure.
