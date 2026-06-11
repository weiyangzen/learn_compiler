# Research: sources/llvm-project/llvm/test/tools/llvm-ml/dot_operator.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/dot_operator.asm`
Purpose: tests struct field access via the `.` operator with flexible whitespace and nested type qualification. Important symbols/configuration: `FOO` and `BAR` structs, variable `var`, direct offset queries (`FOO.a`) and memory references (`var.BAR.f`, `BYTE PTR var[FOO.c]`). Dependencies/integration: parser must disambiguate dotted member access, type-qualified offsets, and RIP-relative addressing in 64-bit output. Risks/study notes: whitespace tolerance is a big part of the test surface.
