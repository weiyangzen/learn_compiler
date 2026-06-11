# Research: sources/llvm-project/llvm/test/tools/llvm-ml/builtin_symbols_t5.inc

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/builtin_symbols_t5.inc`
Purpose: helper include file for `builtin_symbols.asm`. Important symbols/configuration: echoes `@FileCur` and `@FileName` to test include-file context. Dependencies/integration: only meaningful via inclusion. Risks/study notes: verifies file-name canonicalization separately from the main source file.
