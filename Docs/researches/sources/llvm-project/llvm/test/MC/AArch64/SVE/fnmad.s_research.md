# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmad.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmad.s`
Purpose: positive encode/decode checks for `fnmad` on `.h/.s/.d`, plus MOVPRFX compatibility. Important configuration is the standard SVE/SME/unknown matrix. Integration role: covers one member of the FMA-family opcode cluster where sign/operation bits are easy to regress. Risks/study notes: neighboring `fnmla/fnmls/fnmsb` files differ mainly in encoding bits, so cross-file comparison is useful when debugging tablegen changes.
