# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw-sve-only.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw-sve-only.s`
SVE-only encode/disassemble coverage for `ld1sw` forms excluded from SME/streaming mode. Key symbols are the `lsl #2`/`uxtw`/`sxtw` scalar+vector patterns and vector+immediate `#124`; the main risk is opcode-bit drift across very similar `ld1sw`/`ld1w` encodings.
