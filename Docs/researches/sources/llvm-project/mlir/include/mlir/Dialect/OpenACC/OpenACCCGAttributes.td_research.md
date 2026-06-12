# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCCGAttributes.td

## Purpose
Defines OpenACC code-generation attributes that describe GPU parallel dimensions used for privatization, barrier placement, and loop work-sharing.

## Important APIs/data structures
`OpenACC_GPUParallelDimAttr` represents one dimension and declares predicates for sequential/thread/block levels, factories from `gpu::Processor`, indexed thread/block factories, ordering, and adjacent-dimension helpers. `OpenACC_GPUParallelDimsAttr` represents an ordered list with predicates for sequential, parallel, multidimensional, block-level, and thread-level classifications.

## Control flow
The file is declarative TableGen with custom assembly formats and extra C++ method declarations. Runtime behavior is implemented in corresponding C++ sources.

## Dependencies
Relies on the OpenACC attribute base class `OpenACC_Attr` and references MLIR GPU processor concepts in extra declarations.

## Integration points
These attributes annotate codegen decisions for OpenACC lowering to GPU constructs. They help later passes reason about nesting, privatization scope, barriers, and mapping to thread/block dimensions.

## Risks
Dimension ordering and factory mappings must stay consistent with GPU dialect processor semantics. Incorrect custom parser/printer or hierarchy helpers would misrepresent parallelism assignment.

## Test/build signals
Attribute TableGen generation, custom assembly parser/printer tests, and codegen tests that inspect parallel-dimension attributes are key signals.
