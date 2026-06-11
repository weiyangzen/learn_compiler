# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/riscv-lmul-instrument-no-data-is-err.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/riscv-lmul-instrument-no-data-is-err.s`
- Purpose: negative parser test for missing LMUL instrument payload.
- Important symbols/config: malformed comment `# LLVM-MCA-RISCV-LMUL`; checks exact diagnostic text and caret location.
- Dependencies/integration: comment parser/error reporter, `not llvm-mca`, `FileCheck`.
- Risks/study notes: diagnostic wording is pinned; useful for UX stability but brittle to message refactors.
