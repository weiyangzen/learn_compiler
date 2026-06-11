# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/eors.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eors.s`
Positive test for `eors` predicate-result encodings, including aliasing to `nots` when the two source predicates match. Its role is to protect opcode selection and canonical disassembly within the predicate boolean subset.
