# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Utils/Utils.cpp

## Purpose
Provides small shared GPU utility functions, currently converting GPU all-reduce operation enums into vector combining kinds.

## Important APIs/data structures
The key API is `gpu::convertReductionKind(gpu::AllReduceOperation mode)`, returning `vector::CombiningKind`.

## Control Flow
The function switches over GPU reduction modes such as add, multiply, min/max signed/unsigned, min/max floating, and/or/xor, returning the corresponding vector combining enum. Unsupported modes call LLVM fatal error handling.

## Dependencies
Depends on `mlir/Dialect/GPU/Utils/GPUUtils.h` and LLVM error handling. It also depends logically on Vector combining kinds through the included utility declarations.

## Integration Points
Used by GPU lowering code such as subgroup-reduce lowering to share reduction-mode mapping with vector arithmetic helpers.

## Risks
Adding a new GPU all-reduce operation without updating this switch will hit fatal error handling at runtime. Enum semantics must remain aligned between GPU and Vector dialects.

## Test/build signals
Tests should indirectly cover every reduction kind through lowering patterns. Build failures would indicate missing header or enum dependency updates.
