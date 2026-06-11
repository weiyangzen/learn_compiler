# Research: sources/llvm-project/llvm/test/MC/X86/x86_64-asm-match.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_64-asm-match.s`
This test is about matcher internals, not final encodings: with `-debug-only=asm-matcher`, it checks opcode-candidate enumeration, operand-class rejection, and eventual selection for several ambiguous mnemonics. Important symbols are the matcher classes shown in the debug log (`MCK_FR16`, `MCK_Mem128`, `MCK_GR32orGR64`, etc.) and the sample instructions `pshufb`, `sha1rnds4`, `pinsrw`, `crc32l`, `maskmovdqu`, and Intel-syntax `punpcklbw`. Integration role: regression coverage for TableGen-generated assembler matching behavior. Risk is brittleness to benign matcher-debug wording changes; the upside is precise visibility into why a form matched.
