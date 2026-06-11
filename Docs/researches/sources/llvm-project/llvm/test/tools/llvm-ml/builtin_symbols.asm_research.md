# Research: sources/llvm-project/llvm/test/tools/llvm-ml/builtin_symbols.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/builtin_symbols.asm`
Purpose: tests built-in MASM symbols like `@Version`, `@Line`, `@FileCur`, `@FileName`, `@Date`, and `@Time`. Important symbols/configuration: uses `TEXTEQU`, `%ECHO`, conditional `if`, an included file, and fixed-time mode via `--timestamp=0 --utc`. Dependencies/integration: touches preprocessor expansion, include context tracking, and deterministic time injection. Risks/study notes: split `CHECK-REALTIME`/`CHECK-FIXEDTIME` avoids flaky wall-clock dependence while still testing live values.
