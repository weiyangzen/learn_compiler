# Research: sources/llvm-project/llvm/test/tools/llvm-ml/alias.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/alias.asm`
Purpose: tests MASM `alias <a> = <b>` lowering in `llvm-ml` by inspecting COFF symbols. Important symbols/configuration: aliases to defined procs, undefined symbols, forward-defined proc `bar`, and alias-to-alias (`t5 -> t2`); expects `WeakExternal` aux symbols with `Search: Alias`. Dependencies/integration: couples `llvm-ml` output to `llvm-readobj --syms` COFF weak external encoding. Risks/study notes: covers symbol-table semantics rather than emitted code; especially useful for linker-visible alias behavior.
