# Research: sources/llvm-project/llvm/test/MC/X86/encoder-fail.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/encoder-fail.s`
Purpose: negative test that legacy high-8 registers (`ah/bh/ch/dh`) cannot be encoded when EVEX/REX/REX2 is required. Important symbols/config: both AT&T and Intel syntax cases, including explicit `{rex}` / `{rex2}` and newer instructions like `ccmpa`. Integration role: validates operand-eligibility checks before encoding; risk/study note: the failure reason is architectural encoding impossibility, not parser ambiguity.
