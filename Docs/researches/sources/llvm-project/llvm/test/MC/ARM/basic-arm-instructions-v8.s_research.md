# Research: sources/llvm-project/llvm/test/MC/ARM/basic-arm-instructions-v8.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/basic-arm-instructions-v8.s`
Purpose: focused Armv8 extension test for A32-only additions like `hlt`, new `dmb/dsb` barrier operands, and `sevl`, with rejection on Armv7. Important config: `armv8` vs `armv7`, condition-code alias `hltal`, and v8-only barrier mnemonics `ishld/oshld/nshld/ld`; integration role: checks new architecture revision adds operands or instructions without affecting older targets; study note: useful reference for which barrier names are new semantics rather than new opcodes.
