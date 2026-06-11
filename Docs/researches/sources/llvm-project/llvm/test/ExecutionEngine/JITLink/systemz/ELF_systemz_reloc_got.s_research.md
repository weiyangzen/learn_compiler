# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_got.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_got.s`
Purpose: exhaustive GOT-family relocation test for SystemZ across code and data forms: `GOTENT`, `GOTPLTENT`, `GOT12/20/16/32/64`, `GOTPLT*`, `GOTPC`, and `GOTPCDBL`. `main` materializes `_GLOBAL_OFFSET_TABLE_`, code labels use `.reloc` plus `larl`/load instructions, and data labels reserve fixup slots with `.space`. Dependencies are absolute `foo` and `bar`; integration role is validating both GOT entry synthesis and offset computation relative to GOT vs use-site. Risk: very broad but value-focused, so control-flow or dead-strip interactions are not covered.
