# Research: sources/llvm-project/llvm/test/MC/ARM/directive-object_arch.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-object_arch.s`
Purpose: object-file companion confirming `.object_arch armv4` overrides `CPU_arch` while `.arch armv7` still sets `CPU_name=7`. Integration is object metadata emission; risk is duplication with `-2.s` aside from ordering context.
