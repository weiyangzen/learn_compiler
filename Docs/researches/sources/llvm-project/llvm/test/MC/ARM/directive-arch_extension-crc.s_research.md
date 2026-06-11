# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-crc.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-crc.s`
Purpose: validates `.arch_extension crc` acceptance rules and `nocrc` disablement. Important behavior is that `crc` is illegal on ARMv7 bases, but on ARMv8 `nocrc` should remove access to CRC instructions; integration is extension legality vs base architecture and instruction gating; risk is verbose duplication across six mnemonics.
