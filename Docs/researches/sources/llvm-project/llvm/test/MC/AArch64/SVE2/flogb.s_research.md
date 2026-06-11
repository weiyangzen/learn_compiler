# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/flogb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/flogb.s`
Purpose: positive assembly/disassembly coverage for `flogb` on `.h/.s/.d`, plus legal prefixed `movprfx` sequences. It uses the usual encode/decode/gating matrix and confirms unknown disassembly without SVE2. Integration role is backend regression coverage for unary FP opcodes and MOVPRFX handling; risk is light lane/register coverage beyond all-`z31` and one prefixed `z4` case. Study note: the file demonstrates compatibility with both predicated and unpredicated prefixing.
