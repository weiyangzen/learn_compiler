# Research: sources/llvm-project/llvm/test/MC/X86/apx/invpcid-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/invpcid-att.s`
Small AT&T test for APX/EVEX `invpcid`, covering one explicit `{evex}` case and one extended-register case using `r19`, `r28`, and `r29`. It depends on `llvm-mc` 64-bit mode and `ERROR-COUNT-2` for i386 rejection; useful as a targeted encoder sanity check, but it covers only two positive encodings.
