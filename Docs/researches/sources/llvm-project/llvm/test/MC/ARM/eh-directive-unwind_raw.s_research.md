# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-unwind_raw.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-unwind_raw.s`
Purpose: positive test for `.unwind_raw` injecting explicit unwind opcodes, including inline and extab-backed entries and interaction with `.setfp`. Important symbols are `save`, `empty`, `extended`, `refuse`, and `stack_adjust`; integration is direct user-specified EHABI opcode insertion and downstream pretty-decoding via `llvm-readobj -u`; risk is that semantic correctness depends on user-provided raw bytes, so coverage is representational more than validated behavior.
