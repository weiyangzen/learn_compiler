# Research: sources/llvm-project/llvm/test/MC/AsmParser/directive_align.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/directive_align.s`
Darwin-centric alignment directive round-trip and warning/error behavior for `.align`, `.align32`, `.balign`, and `.p2align`. Important study note: some invalid alignments are still printed in canonicalized form while warnings/errors are emitted separately.
