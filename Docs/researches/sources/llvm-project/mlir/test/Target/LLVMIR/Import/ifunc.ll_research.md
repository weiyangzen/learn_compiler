# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/ifunc.ll

## Purpose
This test validates import of LLVM indirect functions (`ifunc`) into MLIR LLVM dialect.

## Important APIs/Data Structures
It covers `llvm.mlir.ifunc`, resolver functions, ifunc calls, taking an ifunc address, resolver aliases, aliases of aliases, and linkage/visibility variants such as `linkonce_odr`, hidden, private dso-local, and weak.

## Control Flow
Resolver functions return implementation function pointers, callers invoke the ifunc symbol, and helper functions return the ifunc address. Split sections isolate resolver alias and linkage cases.

## Dependencies
It depends on `mlir-translate --import-llvm --split-input-file`, FileCheck, and LLVM dialect ifunc symbol support.

## Integration Points
IFunc import is part of preserving ELF-style runtime symbol resolution semantics. It intersects with alias import, function pointer handling, and call import.

## Risks
Resolver symbol resolution through aliases is subtle. Losing linkage, visibility, or `dso_local` changes runtime binding behavior.

## Test/Build Signals
FileCheck validates `llvm.mlir.ifunc` declarations, resolver references, calls, and address materialization.
