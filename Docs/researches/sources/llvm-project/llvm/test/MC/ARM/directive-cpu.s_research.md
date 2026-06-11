# Research: sources/llvm-project/llvm/test/MC/ARM/directive-cpu.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-cpu.s`
Purpose: verifies that `.cpu cortex-a8` produces the expected `.ARM.attribute` raw section bytes. Important dependency is `llvm-readobj -S --sd`; integration is CPU directive lowering into EABI attribute section encoding; risk is raw-byte brittleness and single-CPU scope.
