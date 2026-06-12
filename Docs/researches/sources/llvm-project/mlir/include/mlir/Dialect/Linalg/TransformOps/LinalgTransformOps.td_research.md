# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/LinalgTransformOps.td

## Purpose
This TableGen file defines the Linalg-specific Transform dialect operation set. It covers pattern population, bufferization/promotion, decomposition, fusion, generalization/specialization, interchange, pack/unpack lowering, matching, multi-tiling, packing/padding/hoisting, promotion, replacement, scalarization, loop conversion, splitting, reduction tiling, regular tiling, vectorization, vector hoisting, convolution transforms, GPU copy mapping, and Winograd transforms.

## Important APIs/Data Structures
The file defines pattern descriptor ops such as `apply_patterns.linalg.*` and `apply_patterns.tensor.fold_into_pack_and_unpack`; transform ops including `structured.bufferize_to_allocation`, `structured.promote_tensor`, `structured.decompose`, `structured.eliminate_empty_tensors`, `structured.fuse`, `structured.fuse_into_containing_op`, `structured.generalize`, `structured.specialize`, `structured.interchange`, `structured.lower_pack`, `structured.lower_unpack`, `structured.match`, `structured.multitile_sizes`, `structured.pack`, `structured.pack_greedily`, `structured.pack_transpose`, `structured.pad`, `structured.pad_tiling_interface`, `structured.hoist_pad.*`, `structured.promote`, `structured.replace`, `structured.scalarize`, `structured.convert_to_loops`, `structured.decompose_interface`, `structured.rewrite_in_destination_passing_style`, `structured.split`, `structured.split_reduction`, reduction tiling ops, `structured.continuous_tile_sizes`, `structured.tile_using_for`, `structured.tile_using_forall`, vectorization/hoisting ops, convolution conversion/transpose ops, `structured.transpose_matmul`, `structured.insert_slice_to_copy`, `structured.gpu.map_copy_to_threads`, `structured.winograd_conv2d`, and `structured.decompose_winograd_op`.

Most operations implement `TransformOpInterface` and `MemoryEffectsOpInterface`, frequently with `FunctionalStyleTransformOpTrait`, `TransformEachOpTrait`, and `ReportTrackingListenerFailuresOpTrait`. Many expose `apply` or `applyToOne` declarations in `extraClassDeclaration`.

## Control Flow
Transform scripts use these ops to navigate payload IR, then mutate or replace matched operations. Functional-style ops typically consume a target handle, apply to each payload op, and return new handles for transformed operations or created helper operations. Pattern descriptor ops collect rewrite patterns for a surrounding transform pattern application op. Tiling, packing, padding, vectorization, and decomposition ops declare mixed static/dynamic operands so transform parameters or payload handles can drive code generation.

The file uses custom assembly heavily: dynamic index lists, semi-function type syntax, oilists for optional clauses, and specialized type printers. Failure modes are part of the contract: many ops ignore unsupported payload ops and drop them from results, while some produce silenceable or definite failures for invalid targets or malformed dynamic inputs.

## Dependencies
It includes Linalg enums, Linalg transform enums, Transform dialect attributes/types/interfaces, SCF device mapping, side-effect and infer-type interfaces, op base, and region kind interfaces. Generated declarations/definitions are wired by the TransformOps CMake file and included by `LinalgTransformOps.h`.

## Integration Points
These operations are the main programmable interface for Linalg optimization through the Transform dialect. They integrate with Linalg IR, tensor/memref/bufferization/vector/scf/affine transformations, GPU mapping heuristics, and generated match ops. They also provide documentation through `add_mlir_doc`.

## Risks
This file has broad compatibility impact: op names, argument names, result ordering, custom syntax, and failure modes are user-facing transform IR contracts. Static/dynamic mixed size handling needs strong verifier coverage. Many ops return multiple handles whose ordering matters. Some transforms are explicitly heuristic or experimental (`replace`, GPU copy mapping, Winograd), so callers need robust failure handling. Tiling and vectorization options can produce invalid or inefficient IR if shape, rank, or interface assumptions drift.

## Test/Build Signals
Build signals include successful generation of `LinalgTransformOps.h.inc` and `.cpp.inc`, generated docs, and compilation of implementation files that define the declared `apply`/`applyToOne` methods. Functional tests should cover parser/printer round trips, verifier failures, static and dynamic size operands, each failure mode, handle consumption/production, and representative end-to-end transform scripts for tiling, fusion, packing, padding, vectorization, convolution conversion, and GPU copy mapping.
