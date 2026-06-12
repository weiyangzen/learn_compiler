# Research: sources/llvm-project/mlir/lib/Conversion/ControlFlowToLLVM/ControlFlowToLLVM.cpp

## Purpose
Lowers ControlFlow dialect branch, conditional branch, switch, and assert operations to LLVM dialect control-flow operations and registers the ControlFlow Convert-to-LLVM interface.

## Important APIs/data structures
`AssertOpLowering` expands `cf.assert` into a condition, message printing through `LLVM::createPrintStrCall`, optional `abort`, and `llvm.unreachable`. `getConvertedBlock` converts successor block signatures. `flattenValues` supports one-to-N type conversion for branch operands. Lowering patterns handle `cf.br`, `cf.cond_br`, and `cf.switch`.

## Control Flow
Branch patterns convert destination block signatures to match adapted operands, flatten converted values, and emit `llvm.br`, `llvm.cond_br`, or `llvm.switch`. The assert pattern splits the current block, creates continuation and failure blocks, emits failure-side runtime calls, then replaces the assert with an LLVM conditional branch. The direct pass marks non-ControlFlow dialect operations dynamically legal, builds an `LLVMTypeConverter`, populates patterns, and applies partial conversion.

## Dependencies
Uses ControlFlow dialect, LLVM dialect, LLVM common conversion target/patterns, print-call helper utilities, function call utilities, builtin ops, pass infrastructure, and dialect conversion.

## Integration Points
`registerConvertControlFlowToLLVMInterface` adds `ControlFlowToLLVMDialectInterface` so generic `convert-to-llvm` can pull CF lowering patterns.

## Risks
Block signature conversion is sensitive to one-to-N conversions and predecessor constraints. Attribute forwarding is intentionally broad for compatibility and may carry unexpected attributes. `cf.assert` lowering inserts runtime functions and changes block structure.

## Test/build signals
Tests should cover branch operands with type conversion, conditional branch weights and attributes, switch case operands, assert with abort and message printing, direct pass legality, and generic Convert-to-LLVM integration.
