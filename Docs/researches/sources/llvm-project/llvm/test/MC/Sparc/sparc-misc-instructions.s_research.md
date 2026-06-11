# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-misc-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-misc-instructions.s`
Purpose: tiny alias/canonicalization check for `unimp` and `illtrap`. It proves both spellings and omitted immediates normalize to `unimp 0`; integration role is preserving legacy mnemonic compatibility.
