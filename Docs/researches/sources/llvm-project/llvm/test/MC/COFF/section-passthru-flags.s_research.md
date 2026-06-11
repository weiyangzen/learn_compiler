# Research: sources/llvm-project/llvm/test/MC/COFF/section-passthru-flags.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/section-passthru-flags.s`
Purpose: checks that unknown/pass-through section flags are preserved in asm output. Important flags are `"wn"`, `"y"`, and `"dws"`; integration is streamer round-tripping rather than object semantics.
