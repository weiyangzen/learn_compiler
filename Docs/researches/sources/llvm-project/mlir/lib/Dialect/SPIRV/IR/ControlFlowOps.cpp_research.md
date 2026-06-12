# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/ControlFlowOps.cpp

## Purpose

`ControlFlowOps.cpp` implements SPIR-V control-flow operation parsing, printing, successor operand interfaces, symbol-use verification, structured control-flow region verification, select availability, and helper builders.

## Important APIs/data structures

- Branch operations: `BranchOp::getSuccessorOperands()`, `BranchConditionalOp` parse/print/verify and successor operands.
- Calls: `FunctionCallOp::verify()`, `verifySymbolUses()`, and call interface accessors.
- Switches: `SwitchOp` builders, verifier, successor operands, and `getSuccessorForOperands()`.
- Structured ops: `LoopOp` parse/print/build, region block accessors, `verifyRegions()`, and `addEntryAndMergeBlock()`.
- `SelectionOp` parse/print/verify, block accessors, `addMergeBlock()`, and `createIfThen()`.
- Other verifiers include `ReturnOp`, `ReturnValueOp`, `SelectOp`, and `UnreachableOp`.

## Control Flow

Parsing helpers assign default control attributes when none are present. Conditional branch parsing resolves the i1 condition, optional branch weights, true successor operands, false successor operands, and segment sizes. Function-call verification resolves the callee symbol in the nearest symbol table and compares operand/result arity and types with the callee function type.

Structured `LoopOp` verification enforces SPIR-V layout: entry block, header block, continue block, and final merge block with exactly one `spirv.mlir.merge`; only entry and continue may branch to the header. `SelectionOp` similarly requires a non-empty header plus final merge block. Both check that merge-yielded types match operation result types.

## Dependencies

The file depends on SPIR-V enums, ops, types, `CallInterfaces`, SPIR-V op/parsing utilities, LLVM interleaving utilities, and MLIR successor/call/symbol infrastructure.

## Integration Points

It backs generated SPIR-V control-flow op classes and their MLIR interfaces. It integrates with symbol tables for `spirv.FunctionCall`, region verifiers for structured control flow, successor operand mutation for CFG analyses, and availability modeling for `spirv.Select`.

## Risks

Structured-control verification encodes block-order invariants; transformations that reorder or temporarily leave malformed regions can fail verification. Branch weights must contain exactly two values and not both be zero. `UnreachableOp` performs only local reachability checks beyond entry-block rejection, so deeper reachability remains a known TODO.

## Test/build signals

Tests should cover branch assembly with weights, call symbol resolution and type mismatches, switch literal/target consistency, loop/selection merge block layout errors, select vector condition rules and version availability, and unreachable placement. Build signal is successful compilation and SPIR-V verifier tests passing.
