# Research: sources/llvm-project/llvm/test/MC/AVR/inst-family-set-clr-flag.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-family-set-clr-flag.s`
Purpose: verifies all flag set/clear aliases (`sec`, `sez`, `sen`, `sev`, `ses`, `seh`, `set`, `sei`, and corresponding `cl*`) map to `bset`/`bclr` encodings. Important role is alias symmetry: both generic and named forms must assemble identically and disassemble canonically to the named mnemonics. Risk is low but printer alias preferences are central.
