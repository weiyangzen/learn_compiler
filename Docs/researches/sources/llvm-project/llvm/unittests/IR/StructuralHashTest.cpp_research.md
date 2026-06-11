# Research: sources/llvm-project/llvm/unittests/IR/StructuralHashTest.cpp

Source group: `group-007250-a2196c622774`
Grouped report: `Docs/researches/groups/group-007250-a2196c622774_research.md`

## `sources/llvm-project/llvm/unittests/IR/StructuralHashTest.cpp`
Purpose: tests `StructuralHash` and `StructuralHashWithDifferences` for modules/functions, both in coarse mode and in detailed mode that includes operands/types/predicates.

Important symbols/configuration:
- `parseIR` builds test modules and prints parser diagnostics on failure.
- `StructuralHash(*M)` / `StructuralHash(*F)` compare coarse structural shape.
- Optional `true` flag enables more detailed hashing that distinguishes return types, operand values, comparison predicates, intrinsic IDs, callees, etc.
- `StructuralHashWithDifferences` returns `FunctionHash`, `IndexInstruction`, and `IndexOperandHashMap`; the `IgnoreOp` callback selectively suppresses chosen operand contributions.

Dependencies:
- `llvm/IR/StructuralHash.h`, asm parser, gMock container matchers.

Integration role:
- Defines what kinds of IR differences are intentionally ignored by the coarse hash versus captured by the detailed hash.
- `StructuralHashWithDifferences` is positioned for differential comparison workflows where some operands are intentionally masked out but their hashes are still recorded.

Risks:
- Hash semantics are policy-heavy: tests explicitly bless ignoring declarations, some metadata, function names, coarse type differences, and coarse call target differences.
- Any change in “coarse vs detailed” boundary can alter downstream deduplication or matching behavior.

Study notes:
- The `Differences` test is the clearest example of selective operand ignoring plus side-channel recording of ignored hashes.
- Ignored metadata coverage is narrow and specific to embedded-object/compiler-used metadata shown here.
