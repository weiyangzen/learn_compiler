# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ExpandStridedMetadata.cpp

## Purpose
This file expands operations that manipulate memref metadata into explicit base-buffer, offset, size, and stride computations. It canonicalizes `subview`, `expand_shape`, `collapse_shape`, `reinterpret_cast`, `alloc`, `alloca`, `get_global`, `assume_alignment`, `memory_space_cast`, and nested metadata extraction patterns.

## Important APIs/data structures
The local `StridedMetadata` struct carries `basePtr`, `offset`, `sizes`, and `strides`. Important helpers include `resolveSubviewStridedMetadata`, `resolveReshapeStridedMetadata`, `getExpandedSizes`, `getExpandedStrides`, `getCollapsedSize`, `getCollapsedStride`, and `getProductOfValues`. Rewrite classes include `SubviewFolder`, `ReshapeFolder`, several `ExtractStridedMetadataOp*Folder` patterns, and `RewriteExtractAlignedPointerAsIndexOfViewLikeOp`.

## Control Flow
The subview path extracts source metadata, composes offset as base offset plus offset-times-stride terms, multiplies strides by subview strides, filters dropped dimensions, and either replaces the subview with a reinterpret cast or replaces metadata extraction results directly. The reshape path extracts source metadata and computes reassociation-derived sizes and strides for expand/collapse shape. Alloc-like and get-global paths synthesize identity-layout metadata. Reinterpret-cast, memory-space-cast, assume-alignment, and nested extraction paths push or simplify metadata extraction through view-like wrappers.

## Dependencies
The file depends on Affine IR and affine composition helpers, Arith utilities, MemRef IR, MemRef transform declarations, indexing utilities, builtin types, greedy pattern rewriting, STL extras, bit vectors, and optional values. It uses affine expressions heavily to fold static and dynamic metadata uniformly.

## Integration Points
`memref::populateExpandStridedMetadataPatterns` includes patterns that also rewrite `subview`, `expand_shape`, and `collapse_shape` to reinterpret casts. `memref::populateResolveExtractStridedMetadataPatterns` exposes only metadata-resolution patterns. `ExpandStridedMetadataPass` applies the full set greedily. Other conversions can use the narrower population hook when they only need to resolve `memref.extract_strided_metadata`.

## Risks
Metadata math is subtle around rank-reducing subviews, dropped dimensions, dynamic strides, all-ones collapse groups, and memory-space casts. Some assertions validate static computed offsets/strides against result types only in debug builds. The alloc/get-global folders expect normalized identity layouts, and adding base-buffer uses is avoided in some folders to keep dialect-conversion legality stable.

## Test/build signals
Tests should cover subviews with dynamic offsets/strides, rank reduction, expand/collapse reassociation groups, alloc/alloca/get_global metadata, memory-space casts, and dead base-buffer use behavior. Build coverage requires Affine, Arith, MemRef, and greedy rewrite infrastructure in the MemRef transforms target.
