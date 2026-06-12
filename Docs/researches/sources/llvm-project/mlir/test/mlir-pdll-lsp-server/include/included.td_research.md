# Research: sources/llvm-project/mlir/test/mlir-pdll-lsp-server/include/included.td

## Purpose
Provides a small ODS include fixture for PDLL LSP server tests.

## Important APIs/Data Structures
Defines `Test_Dialect` and `OpMulti` with two i64 operands and two i64 results.
Local definitions observed: `Test_Dialect`; `OpMulti`.

## Control Flow
The file is included by PDLL/LSP tests; TableGen definitions are parsed to offer dialect and op information.

## Dependencies
Depends on `mlir/IR/OpBase.td`.

## Integration Points
Excluded from direct lit discovery by the parent local config and consumed as an include file.

## Risks
The operation currently uses `outs` for arguments, which is likely intentional fixture coverage but unusual for op argument declarations.

## Test/Build Signals
LSP/include tests should resolve `test.multi` and its operands/results.

Source length: 10 lines.
