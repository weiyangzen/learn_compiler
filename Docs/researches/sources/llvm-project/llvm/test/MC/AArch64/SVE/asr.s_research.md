# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/asr.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asr.s`
Positive coverage for three `asr` families: unpredicated immediate, predicated immediate, and register-controlled shifts using same-width or `.d` shift vectors. The file is valuable for study because the encoding series shows how element width and shift-source class alter opcode fields while syntax stays regular.
