# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/IR/XeGPUOps.td

## Purpose

`XeGPUOps.td` is the TableGen source for XeGPU dialect operations. It defines the MLIR surface for Intel GPU tensor descriptors, block and scatter/gather memory operations, DPAS matrix instructions, named barriers, fences, layout conversion, SLM memory descriptors, and low-precision truncation/scaled DPAS.

## Important APIs and Data Structures

The base `XeGPU_Op` adds custom property parsing/printing. Major ops include `create_nd_tdesc`, `prefetch_nd`, `load_nd`, `store_nd`, `prefetch`, `load`, `store`, `dpas`, `atomic_rmw`, `alloc_nbarrier`, `init_nbarrier`, `nbarrier_arrive`, `nbarrier_wait`, `fence`, `convert_layout`, `create_mem_desc`, `load_matrix`, `store_matrix`, `truncf`, and `dpas_mx`. Many ops expose helper methods for mixed static/dynamic offsets, tensor shapes, anchor layouts, source memory spaces, and descriptor layouts.

## Control Flow

This file is declarative: TableGen emits C++ op classes, parsers, printers, builders, verifiers, and interfaces. Runtime control flow is represented by op contracts: descriptor creation feeds block memory operations; loads and stores may carry cache hints and layout anchors; DPAS and DPAS MX consume distributed fragments; barrier ops allocate, initialize, arrive, and wait; conversion ops redistribute layout metadata.

## Dependencies

It includes XeGPU attributes, dialect and type definitions, arith base constraints, shaped interfaces, side-effect interfaces, and view-like interfaces. It depends on generated C++ implementations for custom verifiers and helper methods referenced by `hasVerifier` and declarations.

## Integration Points

The operations are consumed by XeGPU transforms, layout propagation, subgroup/workgroup distribution, lowering to XeVM or SPIR-V-like hardware instructions, and transform dialect operations that set anchors or insert prefetches. Memory effects expose read/write behavior to MLIR analyses.

## Risks

Shape, element type, and layout constraints are central to legality. Mismatched descriptor shapes, invalid cache/transpose/packing combinations, or incorrect anchor layout propagation can break lowering. The duplicated `const_shape` argument spelling in `create_nd_tdesc` is notable because generated accessors and parser behavior depend on TableGen correctness.

## Test/Build Signals

Build signals include successful generation of XeGPU op declarations/definitions and compilation of generated verifiers/builders. Test signals include parser/printer round trips, verifier rejection of invalid shapes and layouts, memory-effect checks, transform pass compatibility, and lowering tests for block IO, gather/scatter, DPAS, barriers, and SLM matrix operations.
