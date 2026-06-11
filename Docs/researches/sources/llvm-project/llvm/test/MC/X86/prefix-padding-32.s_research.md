# Research: sources/llvm-project/llvm/test/MC/X86/prefix-padding-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefix-padding-32.s`
Purpose: checks the exact segment-prefix padding bytes chosen by `-x86-pad-for-align=1 -x86-pad-max-prefix-size=15` in 32-bit mode across many instruction/addressing combinations. Important symbols/config: `.p2align 8`, multiple `andl $foo, ...` forms on `%ecx/%esp/%ebp` with segment overrides and `data16/data32`. Integration role: validates the aligner’s prefix-selection heuristics and legal-prefix limits; risk is wrong prefix kind, incorrect count, or invalid padding on special base registers.
