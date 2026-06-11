# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/no-duplicate-symbols.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/no-duplicate-symbols.s`
- Purpose: regression for issue `llvm-project#62528`, ensuring `llvm-mca` does not report a duplicate symbol error for a single label definition.
- Important configuration: run captures stderr (`2>&1`) and checks only that a specific error string is absent.
- Key symbols/data: trivial assembly with one label `foo:` and one `pushq %rbp`; the important “symbol” is the label itself.
- Dependencies/integration: this tests front-end assembly parsing/symbol-table handling rather than performance modeling.
- Risks/study notes: very small but valuable parser regression guard; line-number-sensitive `CHECK-NOT` text means edits above the label can invalidate the embedded source location in the expected error string.
