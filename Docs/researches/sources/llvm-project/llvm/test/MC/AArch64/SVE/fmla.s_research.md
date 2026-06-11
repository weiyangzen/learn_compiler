# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmla.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmla.s`
- Positive encoding/disassembly test for predicated `fmla` and indexed-lane `fmla`.
- Encodes the lane-form maxima (`z7.h[7]`, `z7.s[3]`, `z7.d[1]`) and verifies valid `movprfx` usage: both predicated/unpredicated before the predicated form, but only unpredicated before indexed form.
- Integration role is high-value because indexed-lane encodings have extra ABI/tooling sensitivity around lane number and restricted register ranges.
