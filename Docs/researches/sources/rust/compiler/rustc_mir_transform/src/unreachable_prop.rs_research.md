# Research: sources/rust/compiler/rustc_mir_transform/src/unreachable_prop.rs

## Purpose
This file propagates `Unreachable` terminators backward through the CFG. If a block can only reach unreachable successors, it is patched to `Unreachable`; if a switch has unreachable arms, those arms can be removed while preserving useful assumptions.

## Important APIs and Data Structures
`UnreachablePropagation` implements `MirPass` and is enabled at MIR opt level 2 or higher. `remove_successors_from_switch` is a reusable helper that patches a `SwitchInt` terminator through `MirPatch` and returns whether the current block is fully unreachable.

The pass tracks known unreachable blocks in an `FxHashSet<BasicBlock>`. The switch helper uses `Size`, `Scalar`, MIR `Assume` intrinsics, and comparison rvalues to preserve value constraints.

## Control Flow
`run_pass` walks blocks in postorder. Existing `Unreachable` blocks are recorded. A `Goto` to an already-unreachable block is replaced by `Unreachable`. A `SwitchInt` is delegated to `remove_successors_from_switch`, which removes unreachable targets when possible. After applying the patch, statements in unreachable blocks are cleared.

`remove_successors_from_switch` computes the discriminant size, builds assumptions for removed values, and creates new switch targets. If all targets are unreachable, it patches to `Unreachable`; if only otherwise remains, it patches to `Goto`; if exactly one explicit reachable value remains and otherwise is unreachable, it emits an equality assumption and patches to `Goto`; otherwise it patches a reduced `SwitchInt`.

## Dependencies
The file depends on MIR traversal, `TerminatorKind`, `SwitchTargets`, `MirPatch`, integer type layout information, and non-diverging intrinsic `Assume`. It uses `TyCtxt` to interpret switch discriminant type widths.

## Integration Points
It works after passes that create unreachable blocks, including impossible-branch optimizations. The assumptions it inserts can be consumed by later range propagation or simplification while preserving codegen-relevant knowledge that a removed switch edge constrained the discriminant.

## Risks
The pass can reduce debuggability, hence the opt-level gate. The switch transformation must preserve information needed by later LLVM/codegen optimizations, especially when an otherwise arm conveys invalid discriminants. Type handling is limited to switch-compatible scalar types and calls `bug!` for unexpected types.

## Test and Build Signals
Tests should assert MIR diffs for gotos to unreachable, fully unreachable switches, single remaining switch arms, and inserted `Assume` statements. Validator passes after transformation and codegen tests for match optimizations are important build signals.
