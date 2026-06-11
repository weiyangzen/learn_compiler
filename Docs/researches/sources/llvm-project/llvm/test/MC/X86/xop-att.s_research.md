# Research: sources/llvm-project/llvm/test/MC/X86/xop-att.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/xop-att.s`
This is a large AT&T-syntax encoding suite for AMD XOP instructions, including 2-, 3-, 4-, and 5-operand forms plus memory variants and immediates. Important symbols are XOP opcodes like `vphsub*`, `vfrcz*`, `vpshl*`, `vprot*`, `vpmacs*`, `vpcom*`, `vpperm`, `vpcmov`, and `vpermil2p{d,s}`; the checks lock down exact XOP/VEX-like prefix bytes and operand ordering. Integration role: encoder regression coverage for a non-mainstream ISA extension that is easy to break due to low usage. Study note: the file is valuable because it exercises unusual operand counts and alternate encoding maps in one place.
