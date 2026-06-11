# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublbt.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublbt.s`
Purpose: positive MC coverage for `ssublbt` across `.h/.s/.d` destinations using top-half source lanes. Integration role is to pin accepted operand shapes, encodings, and fallback `<unknown>` output when disassembling without `+sve2`.
