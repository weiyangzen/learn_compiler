# Research: sources/llvm-project/llvm/test/MC/X86/reloc-macho.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/reloc-macho.s`
Purpose: checks that a same-section local subtraction `La-Lb` in Mach-O emits no relocation. Important symbols: section `foo,bar`, labels `La`, `Lb`. Integration role: minimal expression-folding test for Mach-O; risk is unnecessary relocation emission for resolvable differences.
