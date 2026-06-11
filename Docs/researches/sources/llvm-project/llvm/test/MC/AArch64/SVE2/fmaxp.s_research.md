# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxp.s`
Purpose: positive encoding/disassembly coverage for `fmaxp` over `.h/.s/.d`, including both styles of legal `movprfx` prefix. Standard `RUN` lines enforce SVE2/SME acceptance and unknown fallback without SVE2. Integration role is regression coverage for the non-NaN-minimizing max pairwise form; risk is textual fragility in instruction rendering. Study note: compare with `fmaxnmp.s` to study how LLVM models closely related FP opcodes.
