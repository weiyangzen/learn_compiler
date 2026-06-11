# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lslr.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lslr.s`
Purpose: positive encoding/disassembly coverage for `lslr` on `.b/.h/.s/.d` and MOVPRFX-compatible destructive use. Dependencies are standard MC/FileCheck plus `-sve` unknown decoding. Study note: unlike `lsl.s`, only predicated register forms appear, which highlights `lslr`’s smaller instruction family.
