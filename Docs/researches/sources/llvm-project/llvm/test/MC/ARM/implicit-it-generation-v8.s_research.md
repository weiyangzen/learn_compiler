# Research: sources/llvm-project/llvm/test/MC/ARM/implicit-it-generation-v8.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/implicit-it-generation-v8.s`
Purpose: verifies implicit IT generation for ARMv8.1-M PAC/BTI-style instructions. Important configuration is `thumbv8.1m.main-arm-none-eabi -arm-implicit-it=always -mattr=+pacbti`; symbols `autgeq`, `pacgeq`, `bxauteq` must be grouped under `ittt eq`. Integration role is Thumb implicit-IT formation for newer instruction classes; risk is feature-specific predicability metadata.
