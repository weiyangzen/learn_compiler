# Research: sources/llvm-project/llvm/test/MC/X86/apx/setzucc-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/setzucc-att.s`
- Purpose: tests APX `setzucc` family in AT&T syntax, including aliases.
- Important symbols/config: covers all 16 `setzu*` conditions for register and memory destinations, plus alias spellings like `setzunae`, `setzuc`, `setzuz`, `setzupe`; expects `ERROR-COUNT-46` on `i386`.
- Dependencies/integration: `llvm-mc` encoding plus canonical output normalization through `FileCheck`.
- Risks: alias canonicalization is the main fragile point; mistakes could still encode correctly but print the wrong normalized mnemonic.
- Study notes: EVEX prefix differs from plain `setcc` in the P2 byte (`...0x18...` vs `...0x08...`), which is the clearest encoding cue here.
