# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.1m-pacbti.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.1m-pacbti.s`
Purpose: positive and negative feature test for PACBTI instructions and PAC key system registers. Important config: `-mattr=+pacbti` vs disabled/default targets, `autg/pacg/bxaut`, `mrs/msr` for `pac_key_*`, and hint-space aliases like `hint.w #45/#29/#13/#15`; integration role: checks feature gating, system-register namespace exposure, canonical disassembly, and hint alias decoding; risk/study note: bottom-of-file comment notes error ordering sensitivity for hint-space forms.
