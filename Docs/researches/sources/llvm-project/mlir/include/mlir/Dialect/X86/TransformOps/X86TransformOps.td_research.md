# Research: sources/llvm-project/mlir/include/mlir/Dialect/X86/TransformOps/X86TransformOps.td

## Purpose
This TableGen file defines X86-specific transform dialect pattern descriptor operations. These ops let transform scripts request X86 vector lowering and scheduling pattern sets.

## Important APIs/Data Structures
All operations are in `Transform_Dialect` and implement `PatternDescriptorOpInterface`. Defined ops include `apply_patterns.x86.vector_contract_to_fma`, `vector_contract_to_packed_type_dot_product`, `vector_contract_bf16_to_fma`, `sink_vector_producer_ops`, `shuffle_vector_fma_ops`, and `vector_contract_to_amx_dot_product`.

## Control Flow
The transform ops themselves are declarative descriptors with only `attr-dict` assembly. Runtime behavior comes from transform dialect infrastructure that interprets pattern descriptor ops and appends matching rewrite patterns.

## Dependencies
The file includes transform dialect, transform interfaces, side-effect interfaces, op base, transform attrs/types, and region kind interface TableGen files.

## Integration Points
Generated classes are included by `X86TransformOps.h`. Implementations outside this listed subset map these descriptor ops to functions declared in `X86/Transforms.h`.

## Risks
The op names are user-facing in transform scripts. Renaming them or changing their descriptor semantics can break transform pipelines. Because they carry no explicit attributes, all specialization must be encoded in the implementation of the descriptor.

## Test/Build Signals
TableGen should emit transform op declarations/definitions. Tests should parse transform scripts using these op names and verify they populate the expected X86 pattern sets.
