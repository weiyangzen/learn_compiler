# Research: sources/llvm-project/llvm/test/CodeGen/ARM/deprecated-asm.s

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/ARM/deprecated-asm.s`
- Purpose: checks deprecated ARM assembly warnings and `-no-deprecated-warn` suppression.
- Key symbols/config: two `RUN:` lines, `REQUIRES: asserts`, and a snippet containing `stmia r4!, {r12-r14}` intended to trigger warning/stats behavior.
- Dependencies/integration: uses `llvm-mc` with stats and FileCheck.
- Risks/study notes: this test is diagnostic-sensitive; output text or warning policy changes can break it even if codegen is unchanged.
