# Research: sources/llvm-project/llvm/test/MC/XCOFF/inlineasm.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/XCOFF/inlineasm.s`
This XCOFF test is about preserving inline-asm local-label semantics on AIX/PowerPC. The `#APP/#NO_APP` block contains `1b/2f` numeric local label references, and the check ensures they are rewritten into temporary labels (`L..tmp*`) in printed assembly while preserving control flow. Integration role: MC asm printer behavior for XCOFF inline asm, not object encoding. Risk is backend-specific label mangling drift.
