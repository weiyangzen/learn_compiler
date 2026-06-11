# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/orn-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orn-diagnostics.s`
Purpose: negative tests for vector immediate `orn`, predicate `orn`, and movprfx hazards. It validates logical-immediate encodability, destructive source/dest tying, `.b`-only predicate typing plus zeroing mode, and rejection after predicated `movprfx`. Risk: because `orn` disassembles through complemented `orr` aliases, matcher and printer changes can be subtle here.
