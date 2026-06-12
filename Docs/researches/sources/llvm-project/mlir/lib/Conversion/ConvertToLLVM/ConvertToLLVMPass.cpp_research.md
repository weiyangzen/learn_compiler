# Research: sources/llvm-project/mlir/lib/Conversion/ConvertToLLVM/ConvertToLLVMPass.cpp

## Purpose
Implements the generic `convert-to-llvm` pass that delegates lowering to dialect and operation/attribute interfaces.

## Important APIs/data structures
`ConvertToLLVMPassInterface` abstracts static and dynamic implementations. `LoadDependentDialectExtension` loads dependent dialects advertised by `ConvertToLLVMPatternInterface`. `StaticConvertToLLVM` freezes a target, `LLVMTypeConverter`, and patterns at initialization. `DynamicConvertToLLVM` collects interfaces at initialization but builds target/type converter/patterns per operation using `DataLayoutAnalysis`. `ConvertToLLVMPass` selects implementation based on `useDynamic`.

## Control Flow
Initialization either builds static patterns immediately or records interfaces. Static transform applies the frozen partial conversion. Dynamic transform queries data layout, creates `LowerToLLVMOptions`, builds an `LLVMTypeConverter`, populates dialect interface patterns and op/attribute interface patterns, then applies partial conversion. Interface visiting supports filtered dialect mode with diagnostics for missing dialects/interfaces.

## Dependencies
Uses DataLayoutAnalysis, ConvertToLLVM interfaces, LLVM common type conversion, LLVMDialect, FrozenRewritePatternSet, dialect conversion, pass infrastructure, and LLVM debug logging.

## Integration Points
Dialect-specific files such as ComplexToLLVM and ControlFlowToLLVM register interfaces consumed here. Operation-level `ConvertToLLVMOpInterface` and attribute-level conversion interfaces are only used by the dynamic path.

## Risks
Static mode may miss data-layout-sensitive or op-attribute-specific conversions. Dynamic mode is more flexible but rebuilds patterns per operation. Filter mode requires dialects already loaded. `allowPatternRollback` can improve performance when disabled but depends on pattern compatibility.

## Test/build signals
Tests should cover static vs dynamic modes, data-layout-sensitive lowering, filter-dialect errors, dependent dialect loading, rollback configuration, and operation/attribute conversion interface contributions.
