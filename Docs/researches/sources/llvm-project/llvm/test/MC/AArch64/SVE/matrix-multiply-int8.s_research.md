# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-int8.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-int8.s`
Purpose: positive encoding/disassembly coverage for int8 matrix-multiply and dot-product instructions with `+i8mm`. It also checks that unpredicated `movprfx` is the valid prefixing form. Study note: the file separates vector-form and indexed-form dot products cleanly, which helps when tracing matcher tables.
