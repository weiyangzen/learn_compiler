# Research: sources/llvm-project/mlir/lib/Conversion/ConvertToEmitC/ConvertToEmitCPass.cpp

## Purpose
Implements the generic `convert-to-emitc` pass that discovers dialect-provided EmitC conversion interfaces and applies their patterns.

## Important APIs/data structures
`ConvertToEmitCPassInterface` abstracts implementation setup and transform execution. `LoadDependentDialectExtension` observes loaded dialects implementing `ConvertToEmitCPatternInterface`. `StaticConvertToEmitC` builds a conversion target, type converter, and frozen pattern set. `ConvertToEmitC` is the generated pass wrapper.

## Control Flow
Initialization creates a type converter that accepts `emitc::isSupportedEmitCType`, marks EmitC legal, visits all matching dialect interfaces or the filtered dialect list, and freezes collected patterns. `runOnOperation` applies partial conversion with the prebuilt target and pattern set. Filter mode emits errors for unloaded dialects or dialects without the interface.

## Dependencies
Depends on ConvertToEmitC interface definitions, EmitC dialect, Pass, dialect conversion, FrozenRewritePatternSet through included headers, and LLVM debug support.

## Integration Points
Dialect-specific conversions such as Func-to-EmitC register interfaces consumed by this pass. The dependent dialect extension is added to pass pipelines through `getDependentDialects`.

## Risks
The type converter only preserves EmitC-supported types, so dialect interfaces must handle any required type adaptation. Static initialization sees interfaces available through loaded dialects; missing registration means no patterns are collected.

## Test/build signals
Tests should cover successful aggregate conversion, unsupported type failure, filter-dialect diagnostics, interface discovery, and pass initialization behavior.
