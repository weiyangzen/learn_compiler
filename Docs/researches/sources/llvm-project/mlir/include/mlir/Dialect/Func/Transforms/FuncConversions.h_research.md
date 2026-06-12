# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Transforms/FuncConversions.h

## Purpose
Declares reusable Func dialect conversion patterns for calls, branch interfaces, and returns.

## Important APIs/Data Structures
APIs include `populateCallOpTypeConversionPattern`, `populateBranchOpInterfaceTypeConversionPattern`, and `populateReturnOpTypeConversionPattern`. They work with `RewritePatternSet`, `TypeConverter`, `BranchOpInterface`, and conversion infrastructure.

## Control Flow
Dialect conversion passes populate these patterns to rewrite `func.call`, branch-like ops, and `func.return` operands/results when types are converted. The patterns coordinate with converted function signatures and block argument types.

## Dependencies
Includes pattern matching support, `Support/LLVM.h`, and LLVM STL extras; forward-declares conversion and operation types.

## Integration Points
Used by conversions from Func to LLVM or other dialects and by structural conversion pipelines needing consistent call/return rewrites.

## Risks
Call results, callee signatures, return operands, and branch operands must all be converted consistently. Partial conversion can leave symbol users or terminators invalid.

## Test/Build Signals
Build signals are conversion implementation compilation. Tests should convert functions with calls, returns, and branch interfaces under non-trivial type converters.
