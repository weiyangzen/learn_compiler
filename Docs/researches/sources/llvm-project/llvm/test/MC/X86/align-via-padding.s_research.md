# Research: sources/llvm-project/llvm/test/MC/X86/align-via-padding.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-via-padding.s`
- Purpose: comprehensive test for alignment via both relaxation and prefix padding.
- Important symbols/configuration: `-mcpu=skylake -x86-pad-max-prefix-size=5 -x86-pad-for-align=1`; early block shows short `jmp` promotion plus prefix padding, later loop block shows boundary-friendly loop-header shaping.
- Integration role: exercises the richest path through the layout algorithm, where branch growth and prefix growth both contribute.
- Risks/study notes: the final backward-`jmp` corner case is especially important because extra padding can overflow short-displacement ranges.
