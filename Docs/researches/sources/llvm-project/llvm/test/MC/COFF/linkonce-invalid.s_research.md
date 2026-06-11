# Research: sources/llvm-project/llvm/test/MC/COFF/linkonce-invalid.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/linkonce-invalid.s`
Purpose: negative coverage for malformed `.linkonce` usage. Important cases include unknown COMDAT type, extra operands, missing associative target, and double-application on `multi`; integration is section/COMDAT directive parsing, with study value in enumerating exact failure modes.
