# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-bfc.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-bfc.s`
- Purpose: tests `bfc` mnemonic acceptance as an architecture-dependent pretty-printer/alias over `bfi ... wzr`.
- Important symbols/configuration: before `+v8.2a`, output should canonicalize to `bfi w0, wzr, #1, #5`; with `+v8.2a` and later, output should preserve `bfc`.
- Dependencies: alias printing rules in the assembler/disassembler path, not just parser acceptance.
- Integration role: ensures architecture level affects textual round-tripping, important for assembly normalization tests.
- Risks: easy to break if mnemonic-preference logic changes globally; there is no negative/error path here.
- Study notes: this is an alias/canonicalization test more than an encoding test.
