# Research: sources/llvm-project/llvm/test/MC/ARM/directive-object_arch-3.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-object_arch-3.s`
Purpose: asm-printing check that both `.arch armv7` and later `.object_arch armv4` survive in output. Integration is directive round-tripping rather than object semantics; risk is that it does not verify emitted attributes.
