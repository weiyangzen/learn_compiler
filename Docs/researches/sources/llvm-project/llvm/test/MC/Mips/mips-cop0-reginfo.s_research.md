# Research: sources/llvm-project/llvm/test/MC/Mips/mips-cop0-reginfo.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-cop0-reginfo.s`
- Purpose: ensures Coprocessor 0 register usage is recorded in emitted `.reginfo`.
- Important symbols/config: assembles two `mfc0` instructions and inspects the `.reginfo` section bytes with `llvm-readobj --sections --section-data`.
- Integration/risk/study notes: this is object-metadata coverage rather than instruction text; the hex payload is the real contract.
