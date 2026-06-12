# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVCanonicalization.td

## Purpose
This TableGen file declares SPIR-V declarative rewrite rules used to generate `SPIRVCanonicalization.inc`. It contains logical-not comparison inversions and select/comparison idioms that canonicalize clamp-like patterns into GLSL SPIR-V clamp ops.

## Important APIs/data structures
It includes `PatternBase.td` and `SPIRVOps.td`, defines a `ValuesAreEqual` constraint, and emits `Pat` definitions. The generated pattern names include `ConvertLogicalNotOfIEqual`, `ConvertLogicalNotOfINotEqual`, `ConvertLogicalNotOfLogicalEqual`, `ConvertLogicalNotOfLogicalNotEqual`, and foreach-generated `ConvertComparisonIntoClamp*` classes.

## Control Flow
The declarative patterns match nested op DAGs. Logical-not patterns rewrite `not(eq)` to `neq` and the inverse for integer and logical comparisons. Clamp patterns match two select/comparison forms for min/max bounding and replace them with `SPIRV_GL*ClampOp` variants for float, signed integer, and unsigned integer comparisons.

## Dependencies
The file depends on SPIR-V op TableGen definitions for operation names and on MLIR's pattern generation backend. Its generated output is included by both `SPIRVCanonicalization.cpp` and `SPIRVGLCanonicalization.cpp`.

## Integration Points
Logical-not generated patterns are registered from `spirv::LogicalNotOp::getCanonicalizationPatterns`. Clamp generated patterns are registered by `populateSPIRVGLCanonicalizationPatterns`, making this file part of GLSL-specific canonicalization as well as core SPIR-V canonicalization generation.

## Risks
The clamp rewrites require exact operand equality in one pattern and assume the select/comparison arrangement encodes clamp semantics. Overly broad DAG matching could convert non-clamp logic incorrectly, while overly narrow matching misses optimization opportunities.

## Test/build signals
Build success requires TableGen to generate `SPIRVCanonicalization.inc`. Regression tests should check printed IR before and after canonicalization for logical comparison negation and both clamp recognition forms across float, signed integer, and unsigned integer ops.
