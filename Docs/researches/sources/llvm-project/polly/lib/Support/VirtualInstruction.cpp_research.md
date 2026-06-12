# Research: sources/llvm-project/polly/lib/Support/VirtualInstruction.cpp

## Purpose

`VirtualInstruction.cpp` classifies values and instructions as they appear inside Polly statements and implements reachability marking over statement instructions and memory accesses. This supports later simplification by identifying which modeled operations are actually needed.

## Important APIs and Data Structures

- `VirtualUse::create` classifies a use as `Constant`, `Block`, `Synthesizable`, `Hoisted`, `ReadOnly`, `Intra`, or `Inter`.
- `VirtualUse::print` and `VirtualInstruction::print` provide debugging output.
- `markReachable(Scop *S, LoopInfo *LI, DenseSet<VirtualInstruction> &UsedInsts, DenseSet<MemoryAccess *> &UsedAccs, ScopStmt *OnlyLocal)` is the public reachability driver.
- Internal helpers include `isRoot`, `isEscaping`, `addInstructionRoots`, `addAccessRoots`, `addRoots`, and `walkReachable`.

## Control Flow

Use classification first handles PHI semantics, constants, synthesizable SCEVs, invariant-hoisted values, read-only values, in-region definitions, and memory-access-backed scalar reads. `markReachable` builds root instruction and access lists either for one statement or the whole SCoP. `walkReachable` alternates between memory-access and instruction worklists, following scalar definitions, PHI incoming accesses, access values, instruction operands, and array accesses until a fixed point is reached.

## Dependencies

The file depends on `VirtualInstruction.h`, `Scop`, `ScopStmt`, `MemoryAccess`, `ScopArrayInfo`, `LoopInfo`, ScalarEvolution through `canSynthesize`, and helpers such as `getUseBlock`.

## Integration Points

Simplification and operand-tree transformations use this reachability information to remove dead scalar accesses or instructions without dropping memory writes, terminators, escaping values, or PHI dependencies. `ForwardOpTree.cpp` includes virtual-instruction support when reasoning about operand movement between statements.

## Risks

PHI uses are block-sensitive, so using the ordinary user block would misclassify incoming values. Local and global reachability modes intentionally differ: local mode treats more writes as roots to avoid removing values needed by other statements. Memory kind transitions between original and latest array/value/PHI kinds must be respected. Missing a root can delete necessary side effects; over-marking reduces cleanup effectiveness.

## Test and Build Signals

Tests should cover block and region statements, PHIs in entry and exit blocks, escaping scalar writes, read-only scalar modeling, invariant loads, array accesses, and local-only reachability. Debug dumps should make use kinds and reached accesses understandable.
