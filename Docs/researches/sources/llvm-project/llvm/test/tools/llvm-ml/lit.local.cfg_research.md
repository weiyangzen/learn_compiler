# Research: sources/llvm-project/llvm/test/tools/llvm-ml/lit.local.cfg

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/lit.local.cfg`
Purpose: local lit config for `llvm-ml` tests. Important symbols/configuration: requires X86 target support and adds `.asm`/`.blah` test suffixes. Dependencies/integration: enables this directory’s custom assembly inputs in lit. Risks/study notes: `.blah` inclusion suggests some tests elsewhere may use nonstandard suffixes.
