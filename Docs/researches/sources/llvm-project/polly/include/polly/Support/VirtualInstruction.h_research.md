# Research: sources/llvm-project/polly/include/polly/Support/VirtualInstruction.h

## Purpose

`VirtualInstruction.h` declares abstractions for reasoning about instructions and operands as they appear inside Polly statements rather than only at their physical LLVM IR location. This supports transformations that move, duplicate, synthesize, or scalar-forward instruction values between `ScopStmt`s.

## Important APIs/Data Structures

- `VirtualUse`: classifies how a value is used in a statement.
- `VirtualUse::UseKind`: `Constant`, `Block`, `Synthesizable`, `Hoisted`, `ReadOnly`, `Intra`, and `Inter`.
- `VirtualUse::create`: overloads for creating a virtual use from `llvm::Use` or from a statement/value/scope tuple.
- `VirtualOperandIterator`: forward iterator that yields `VirtualUse` for an instruction's operands in a specific statement.
- `VirtualInstruction`: pair of `ScopStmt *` and `Instruction *`.
- `markReachable`: computes reachable virtual instructions and memory accesses for a SCoP or a local statement.
- `llvm::DenseMapInfo<polly::VirtualInstruction>`: enables use in LLVM dense maps/sets.

## Control Flow

`VirtualUse::create` is the classification entry point. It determines whether a value is constant, a block, synthesizable, hoisted, read-only, intra-statement, or inter-statement, and optionally associates the use with a `MemoryAccess`.

`VirtualInstruction` stores the statement/instruction pair and exposes virtual operands by wrapping the instruction's LLVM operand iterators. Dereferencing a `VirtualOperandIterator` calls `VirtualUse::create` with the iterator's statement and surrounding loop.

Equality and hashing treat the statement pointer and instruction pointer as the identity of a virtual instruction.

## Dependencies

The header includes `polly/ScopInfo.h`, which supplies `Scop`, `ScopStmt`, `MemoryAccess`, and related Polly types, plus LLVM instruction, use, loop, dense-set, and stream types through that include.

## Integration Points

This is used by Polly transformations and analyses that need to know which instructions and scalar accesses are still semantically needed after movement or recomputation. `markReachable` feeds reachable-instruction and reachable-access sets, which can drive dead code elimination, operand-tree forwarding, or scalar dependency handling.

## Risks

- `VirtualInstruction` assumes the same instruction cannot appear multiple times in a statement in semantically different ways; the comment says repeated physical entries compute the same value.
- `VirtualOperandIterator::operator==` asserts both iterators belong to the same user statement.
- `VirtualUse::create` has a `Virtual` flag that can prioritize memory-access information over physical instruction location; callers must choose it consistently.
- `VirtualUse` may store `nullptr` for `InputMA` for many use kinds, so consumers must branch on `UseKind` before requiring a memory access.

## Test/Build Signals

The header guard is `POLLY_SUPPORT_VIRTUALINSTRUCTION_H`. Debug builds expose `dump()` methods when `!NDEBUG` or `LLVM_ENABLE_DUMP` is set. Compile coverage depends on the `DenseMapInfo` specialization and iterator traits being accepted by LLVM containers and algorithms.
