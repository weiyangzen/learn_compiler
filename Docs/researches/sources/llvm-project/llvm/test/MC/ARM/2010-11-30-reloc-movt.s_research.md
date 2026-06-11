# Research: sources/llvm-project/llvm/test/MC/ARM/2010-11-30-reloc-movt.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/2010-11-30-reloc-movt.s`
- Purpose/config: ARM object test for `movw`/`movt` relocation emission with `.eabi_attribute` metadata and a simple function `barf`.
- Key coverage/integration/risk: verifies `.rel.text` contains `R_ARM_MOVW_ABS_NC a`, `R_ARM_MOVT_ABS`, and `R_ARM_CALL foo`; this is directly relevant to linker-facing relocation correctness for split 32-bit symbol materialization.
