# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/GroupOps.cpp

## Purpose

`GroupOps.cpp` implements verification for SPIR-V group and subgroup operations, including broadcasts, shuffles, arithmetic reductions, logical/bitwise operations, and rotate operations.

## Important APIs/data structures

- `verifyGroupNonUniformArithmeticOp()` validates reduction/group arithmetic operation cluster sizes and result/value type relationships.
- `GroupBroadcastOp::verify()` and `GroupNonUniformBroadcastOp::verify()` check broadcast-specific operand constraints.
- `verifyGroupNonUniformShuffleOp()` is shared by shuffle, shuffle down, shuffle up, and shuffle xor ops.
- Verifier methods cover floating, signed integer, unsigned integer, bitwise, logical, multiplication/addition, and rotate KHR group non-uniform ops.
- The file uses SPIR-V scopes, group operations, target ABI helpers, and scalar/vector/integer type predicates.

## Control Flow

Each generated group op calls a local verifier appropriate to its operation family. Broadcast verifiers enforce index/id type and scope constraints. Shuffle verifiers compare value and result shapes and ensure the shuffle id or delta type is valid. Arithmetic, logical, and bitwise reduction verifiers dispatch through a templated helper to enforce operand/result type consistency for each operation class.

## Dependencies

The file depends on generated SPIR-V ops, `TargetAndABI.h`, `SPIRVOpUtils.h`, `SPIRVParsingUtils.h`, and SPIR-V type/enum utilities.

## Integration Points

These verifiers attach to generated group-operation classes in `MLIRSPIRVDialect`. They complement ODS constraints and target-environment capability checks for subgroup and group non-uniform functionality.

## Risks

Group operations have scope- and capability-sensitive rules. Local verifiers enforce type structure but cannot fully replace target-environment validation. Templated verifier reuse reduces duplication but can make diagnostics or special-case rules easy to miss for one operation family.

## Test/build signals

Tests should cover invalid broadcast ids, shuffle type mismatches, arithmetic result/value mismatches, logical vs bitwise type category errors, rotate operand issues, and target-environment capability diagnostics. Build signal is successful compilation into `MLIRSPIRVDialect`.
