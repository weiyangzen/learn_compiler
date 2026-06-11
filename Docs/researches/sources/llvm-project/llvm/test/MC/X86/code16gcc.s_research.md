# Research: sources/llvm-project/llvm/test/MC/X86/code16gcc.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/code16gcc.s`
Purpose: broad `.code16gcc` behavior test for string ops, stack/control-flow ops, and prefix generation. Important symbols/config: many implicit-index instructions (`lods*`, `stos*`, `scas*`, `cmps*`, `movs*`, `outs*`, `ins*`) plus `lcalll`, `retl`, `pushfl/popfl`, `enter`, and indexed `addw`. Integration role: validates that “16-bit code with 32-bit defaults” is modeled correctly in parser/printer/encoder; risk/study note: this is a dense study file for address-size vs operand-size prefix rules.
