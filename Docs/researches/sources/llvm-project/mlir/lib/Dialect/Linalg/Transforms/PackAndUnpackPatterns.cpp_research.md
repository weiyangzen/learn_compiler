# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/PackAndUnpackPatterns.cpp

## Purpose

This file provides rewrite patterns that simplify or fold `tensor.pack` and `tensor.unpack` around reshape, padding, slicing, transposition, and `tensor.empty` producers. The goal is to remove redundant layout operations when pack/unpack already express the same shape or transpose semantics.

## Important APIs/data structures

- `populateFoldIntoPackAndUnpackPatterns` registers folds involving `tensor.pad`, `tensor.extract_slice`, and Linalg transpose-like ops.
- `populateSimplifyPackAndUnpackPatterns` registers pack-to-`tensor.expand_shape` and unpack-to-`tensor.collapse_shape` simplifications.
- `populateFoldPackUnpackIntoTensorEmptyPatterns` removes unpadded pack/unpack from `tensor.empty` sources.
- `ControlFoldIntoPackUnpackFn` lets callers veto folding at a specific operand.
- Helper routines include `getTransposeOpPermutation`, `isPackOn1D`, `checkAndPermute`, and `getNumGtOneDims`.
- Pattern classes cover `SimplifyPackToExpandShape`, `SimplifyUnPackToCollapseShape`, pad/pack folding, unpack/slice folding, four transpose/pack/unpack folding directions, and empty tensor folding.

## Control Flow

Pack simplification first rejects padding, memref semantics, unsupported outer permutations, and cases that cannot form reshape reassociation maps. Valid one-dimensional, innermost, or pad-like pack forms become `tensor.expand_shape`; matching unpack forms become `tensor.collapse_shape`.

Folding patterns inspect immediate producers or consumers. `pad -> pack` folds only for zero low padding, constant compatible padding values, and static proof that folding will not create artificial extra padding. `unpack -> extract_slice` replaces the slice with a new unpack into an empty destination when `canFoldSliceOp` succeeds. Transpose folds compute or infer a permutation from either `linalg.transpose` or a single-body all-parallel Linalg op, then rewrite pack/unpack attributes so the separate transpose operation is removed.

## Dependencies

The file depends on Linalg IR and transform declarations, tensor IR, indexing utilities, static value utilities, shaped type interfaces, and pattern rewriting. It uses Linalg structured op interfaces to identify transpose-like generic operations.

## Integration Points

These pattern population hooks are consumed by Linalg canonicalization and transform pipelines that optimize packed tensor layouts. They integrate directly with `PackOp`, `UnPackOp`, `tensor::PadOp`, `tensor::ExtractSliceOp`, `tensor::EmptyOp`, and transpose-like Linalg operations.

## Risks

Most patterns are tensor-only and explicitly reject memref pack/unpack. Transpose folding is sensitive to permutations crossing tile and non-tile dimensions. Pad folding deliberately refuses dynamic cases because it cannot prove whether artificial padding would be introduced. Incorrect reassociation computation would change tensor layout semantics.

## Test/build signals

Build signals include successful linking against Linalg and tensor transform utilities. Test signals should cover one-dimensional reshape simplifications, innermost pack/unpack, pad folding with and without artificial padding, unpack/extract-slice folding, transpose folds in all four producer/consumer directions, memref rejection, and `tensor.empty` folding behavior.
