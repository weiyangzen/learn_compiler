# Research: sources/llvm-project/llvm/test/MC/ARM/directive-object_arch-2.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-object_arch-2.s`
Purpose: verifies `.object_arch` can override the file’s effective `CPU_arch` attribute even after `.arch armv7`. Important outputs are `CPU_name=7` but `CPU_arch=ARM v4`; integration is separation of assembly-time codegen target from object-declared compatibility target; risk is non-obvious semantics unless paired with the related tests.
