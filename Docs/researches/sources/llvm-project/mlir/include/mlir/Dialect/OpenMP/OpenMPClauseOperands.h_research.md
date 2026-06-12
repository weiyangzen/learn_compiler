# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPClauseOperands.h

## Purpose

`OpenMPClauseOperands.h` declares C++ structures and aliases for OpenMP clause operand bundles. It bridges generated clause operand structures with extra hand-written groupings used by OpenMP operations and frontends.

## Important APIs and Data Structures

- The generated include `mlir/Dialect/OpenMP/OpenMPClauseOps.h.inc` supplies most clause operand structures.
- `DeviceTypeClauseOps` stores a `DeclareTargetDeviceType` with default value `DeclareTargetDeviceType::any`.
- `HostEvaluatedOperands` aliases a generated `detail::Clauses` bundle containing collapse, loop-related, num-teams, num-threads, and thread-limit clause operands.
- `DeclareTargetOperands` aliases a `detail::Clauses<DeviceTypeClauseOps>` bundle.
- `TargetEnterExitUpdateDataOperands` aliases `TargetEnterDataOperands` because target enter, exit, and update data operations share clause shapes.

## Control Flow

The header has no runtime algorithm. Its type aliases select groups of generated clause operand structures that callers can instantiate, fill, and pass through operation builders or utility code.

## Dependencies

It includes `OpenMPOpsAttributes.h`, MLIR built-in attributes, LLVM `SmallVector`, and the generated `OpenMPClauseOps.h.inc`. It depends on generated clause structures such as `CollapseClauseOps`, `LoopRelatedClauseOps`, `NumTeamsClauseOps`, `NumThreadsClauseOps`, `ThreadLimitClauseOps`, and `TargetEnterDataOperands`.

## Integration Points

OpenMP operation builders, parser/printer helpers, and frontends can use these grouped operand structures to keep clause handling consistent. `HostEvaluatedOperands` is particularly relevant for clauses that may be evaluated outside a parent target region.

## Risks

Aliases must stay synchronized with generated clause structures and operation semantics. If target enter/exit/update data clauses diverge, the representative alias could hide a semantic mismatch. The TODO for `indirect` indicates declare-target operand coverage is incomplete.

## Test and Build Signals

Build signals include successful inclusion of generated clause operand headers and compilation of builders using these aliases. Test signals include operation builder tests and parse/print tests for operations whose clauses are represented by these grouped operand structures.
