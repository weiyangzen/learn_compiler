# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-aes-sha2.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-aes-sha2.s`
Purpose: tests explicit enabling/disabling of `aes` and `sha2` extensions via `.arch_extension`. Important symbols are `aesd.8` and `sha1c.32`, plus `noaes`/`nosha2` toggles that must re-disable the instructions; integration is directive-controlled feature masks over ARMv8 bases; risk is only two representative instructions.
