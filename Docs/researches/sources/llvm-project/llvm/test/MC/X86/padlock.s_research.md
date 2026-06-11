# Research: sources/llvm-project/llvm/test/MC/X86/padlock.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/padlock.s`
Purpose: checks VIA PadLock instruction encodings, specifically that `xstore` does not get an implicit `REP` prefix while the crypto/hash instructions do. Important symbols are `xcryptecb/xcryptcbc/xsha1/xsha256/montmul`. Integration role: verifies prefix policy attached to mnemonics, not just opcode bytes; risk is blanket prefix insertion.
