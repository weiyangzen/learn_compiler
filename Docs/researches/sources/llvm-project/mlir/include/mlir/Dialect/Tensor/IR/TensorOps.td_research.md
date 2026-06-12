# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/IR/TensorOps.td

## Purpose
This TableGen file defines the MLIR Tensor dialect operations. It is the declarative source for generated op classes, parsers/printers, builders, verifiers, canonicalization hooks, folder hooks, and interface declarations for core tensor IR operations.

## Important APIs and Data Structures
The central abstractions are `Tensor_Op` and `Tensor_OpWithOffsetSizesAndStrides`, which specialize `Op<Tensor_Dialect, ...>` and common offset/size/stride behavior. Defined ops include `tensor.bitcast`, `cast`, `concat`, `dim`, `empty`, `extract`, `extract_slice`, `from_elements`, `gather`, `generate`, `insert`, `insert_slice`, `rank`, `reshape`, `expand_shape`, `collapse_shape`, `pad`, `parallel_insert_slice`, `scatter`, `splat`, and `yield`. The file models tensor subset metadata with mixed static/dynamic offset, size, and stride attributes plus variadic `index` operands. Reassociative reshape ops use reassociation index attributes, while `pad`, `generate`, and `scatter` use regions.

## Control Flow
The generated control flow is operation-local: parsing and printing follow `assemblyFormat` declarations, builders normalize ergonomic construction forms, and extra C++ declarations delegate nontrivial verification/folding/canonicalization to implementation files. Region-based ops drive nested control flow: `tensor.generate` computes elements from index block arguments, `tensor.pad` yields padding values, `tensor.scatter` updates selected positions, and `tensor.yield` terminates Tensor dialect regions.

## Dependencies
The definitions depend on Tensor dialect base definitions, MLIR op traits, shape/tensor constraints, destination-style and view-like interfaces, tiling/bufferization-related interfaces, and reassociation utilities. The generated C++ is consumed through the Tensor dialect headers and implementation libraries rather than directly from this `.td` file.

## Integration Points
This file feeds MLIR TableGen to produce `TensorOps.h.inc` and related generated declarations/definitions. Transform, bufferization, tiling, canonicalization, folding, and verifier code all rely on the op names, operands, result types, traits, and extra declarations here. `extract_slice` and `insert_slice` are especially important integration points for tiling, vector transfer folding, bufferization, and subset insertion.

## Risks
Offset/size/stride ops must keep static attributes and dynamic operands consistent; small declarative changes can silently affect parser formats, generated accessor names, and downstream rewrite patterns. Rank-reducing slice and reassociative reshape semantics are subtle and are used by many passes. Region argument/yield type mismatches in `pad`, `generate`, or `scatter` can surface late if verifier hooks are weakened.

## Test and Build Signals
Build signals are TableGen generation of Tensor op declarations/definitions and successful compilation of Tensor dialect users. Test signals should include parser/printer round trips, verifier diagnostics for malformed offsets/ranks/reassociation, canonicalization/folding tests, and pass tests covering subset, pad, gather/scatter, and reshape interactions.
