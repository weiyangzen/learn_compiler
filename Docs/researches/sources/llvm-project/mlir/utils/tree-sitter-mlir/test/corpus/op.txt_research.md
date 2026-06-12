# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/test/corpus/op.txt

## Purpose

This corpus file validates tree-sitter-mlir parsing for a broad set of MLIR operation syntaxes outside the core function and control-flow baselines. It concentrates on dialect-specific pretty operation forms for linalg, tensor, memref, cf, vector, arith, and bufferization.

Each section is a standalone parser regression case with MLIR source and an expected syntax tree.

## Important APIs/Data Structures

- Operation structure: `operation`, `op_result`, `custom_operation`, `region`, `entry_block`, `block`, and `block_arg_list`.
- Dialect nodes: `linalg_dialect`, `tensor_dialect`, `memref_dialect`, `vector_dialect`, `arith_dialect`, `cf_dialect`, `bufferization_dialect`, and `func_dialect`.
- Tensor operation helpers: `nested_idx_list`, `gather_dims_attr`, `scatter_dims_attr`, `unique_attr`, shape lists, index lists, and `function_type`.
- Linalg structures: `ins`, `outs`, block argument lists, inline attribute dictionaries, indexing maps, iterator types, and yield regions as parsed into dialect and attribute nodes.
- Memref structures: allocation/cast/copy forms, shape reassociation lists, realloc operands, prefetch flags, rank/store forms, and reinterpret-cast offset/size/stride syntax.
- Vector structures: vector types, `vector.splat`, `vector.transfer_read`, `vector.transfer_write`, masks, permutation maps, and `in_bounds` attributes.
- Type nodes: `tensor_type`, `memref_type`, `vector_type`, `integer_type`, `float_type`, `index_type`, and unranked forms.

## Control Flow

The corpus proceeds by operation family:

- Linalg map/generic sections validate input/output operand groups, optional `ins`, region block arguments, yields, and attribute dictionaries with affine maps and iterator strings.
- Tensor sections cover reshape, gather/scatter, extract/insert slice, generate/yield/extract, insert, from_elements, pad, splat, pack, and unpack forms.
- Memref sections cover allocation, cast, copy, expand/collapse shape, realloc, prefetch, rank, store, and reinterpret cast.
- Smaller dialect-specific sections cover `cf.assert`, `vector.splat`, `arith.cmpi` with a quoted predicate, `bufferization.alloc_tensor`, and vector transfer reads/writes.

Nested control appears inside operation regions, especially linalg maps/generics and tensor generation/padding. Those regions reuse the same parser concepts as function bodies but are attached to operation-specific syntax.

## Dependencies

The file depends on tree-sitter corpus-test conventions and on local grammar rules for many MLIR dialect pretty forms. It is particularly sensitive to shared grammar for operand lists, result assignment, type lists, attributes, regions, affine maps, vector types, tensor/memref ranked shapes, and nested index lists.

No semantic MLIR verification occurs. For example, tensor gather dimensions, memref layout legality, and vector transfer map validity are only parsed as text.

## Integration Points

This is one of the main integration corpora for dialect-specific operation parsing. It checks that shared grammar primitives can compose with many pretty forms without falling back to generic parsing or producing ambiguous trees.

It also protects editor-facing integrations for common MLIR workflows: linalg transformations, tensor shape manipulation, memref buffer operations, vectorization, and bufferization.

## Risks

- The file spans many dialects, so a shared grammar edit can cause widespread expected-tree churn.
- Tensor and memref reshape forms both use reassociation lists but differ by dialect and surrounding syntax.
- Slice, gather, scatter, transfer, and reinterpret-cast operations use dense bracket syntax where operand lists, static indices, dynamic values, and attributes can be confused.
- Optional clauses such as `nofold`, `copy`, `size_hint`, `memory_space`, masks, `in_bounds`, and `unique` are syntax-sensitive and easy to parse in the wrong position.
- Some operation families include regions with block arguments and terminators; regressions may appear as either operation parse failures or malformed nested region trees.

## Test/Build Signals

The primary signal is the tree-sitter corpus test for this file. Passing requires exact tree matches across all operation families, including specialized nodes such as `nested_idx_list`, `gather_dims_attr`, `scatter_dims_attr`, `unique_attr`, and dialect-specific operation nodes.

For triage, failures grouped near linalg sections point to operand-group or region parsing; tensor/memref failures usually point to shape, index, or reassociation parsing; vector transfer failures point to affine-map attributes, masks, or vector type parsing.
