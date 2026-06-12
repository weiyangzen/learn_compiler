# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVGLCanonicalization.h

## Purpose
Declares a registration function for SPIR-V GLSL-specific canonicalization patterns. It exists because GL extended ops are not always available and should not always participate in default canonicalization.

## Important APIs/Data Structures
The single public API is `mlir::spirv::populateSPIRVGLCanonicalizationPatterns(RewritePatternSet &results)`. The key data structure is `RewritePatternSet`, with `MLIRContext` included as supporting pattern infrastructure.

## Control Flow
No pattern logic is implemented here. The intended flow is that a pass or setup routine creates a `RewritePatternSet`, calls this function when GL ops are legal/available, and then applies the populated rewrite patterns through normal MLIR rewrite infrastructure.

## Dependencies
The file includes `mlir/IR/MLIRContext.h` and `mlir/IR/PatternMatch.h`. It depends conceptually on GL op definitions, but does not include `SPIRVGLOps.td` or generated op headers directly.

## Integration Points
The function is an opt-in hook for canonicalization involving GLSL extended instructions. It separates GL-specific rewrites from default canonicalizers so target environments without `GLSL.std.450` support do not accidentally introduce unavailable operations.

## Risks
The comment contains the main correctness concern: these patterns cannot run unconditionally. A caller that invokes this function without checking target availability could canonicalize generic SPIR-V or other ops into GL extended ops that are illegal for the selected environment. Conversely, not calling it when GL ops are available can miss simplifications.

## Test/Build Signals
Build success requires the declaration to match its implementation. Test signals should cover that GL-specific canonicalization is populated only through this function and that rewrites using GL ops are gated by callers according to availability. Include-only compilation is also useful because this is a small public header.
