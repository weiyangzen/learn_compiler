# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalt.s`
Purpose: positive MC coverage for `fmlalt` encodings in vector and indexed-lane forms, with legal unpredicated `movprfx` prefixes. Dependencies and role match `fmlalb.s`: encode/decode, feature gating, and fallback disassembly checks. Risk is narrow data-point sampling but it spans both plain and indexed forms. Study note: the byte differences from `fmlalb.s` expose the backend’s top-vs-bottom sub-opcode field.
