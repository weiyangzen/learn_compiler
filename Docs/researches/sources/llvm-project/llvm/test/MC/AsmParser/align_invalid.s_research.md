# Research: sources/llvm-project/llvm/test/MC/AsmParser/align_invalid.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/align_invalid.s`
Cross-target test for `.align` semantics: ELF requires power-of-two byte alignment while Darwin treats `.align` as log2 and rejects large values differently. Integration role is target-specific directive semantics in the generic parser/streamer layer.
