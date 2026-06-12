# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToAMX/VectorToAMX.h

## Purpose

This header declares the vector-to-X86 AMX conversion pass and pattern-population API.

## Important APIs and Data Structures

The generated pass declaration is selected with `GEN_PASS_DECL_CONVERTVECTORTOAMX`. The public API is `populateVectorToAMXConversionPatterns(RewritePatternSet &)`.

## Control Flow

Clients populate rewrite patterns that convert eligible Vector dialect operations to X86 AMX dialect operations, or use the generated pass declaration for pipeline execution.

## Dependencies

The header includes `mlir/IR/PatternMatch.h` and generated pass declarations. Semantic dependencies include Vector, X86 AMX, affine, arith, memref, and SCF dialects as reflected by `Passes.td`.

## Integration Points

This conversion is an architecture-specific vector lowering path for AMX-capable x86 targets, likely sequenced before lower-level LLVM conversion of X86 dialect operations.

## Risks

AMX has strict tile and hardware constraints; pattern applicability must avoid invalid vector shapes or memory layouts. Pass dependency declarations must load all helper dialects used in generated IR.

## Test and Build Signals

Build signals include generated pass declaration and pattern implementation availability. Test signals include vector operations lowering to X86 AMX ops for supported shapes and leaving/rejecting unsupported cases.
