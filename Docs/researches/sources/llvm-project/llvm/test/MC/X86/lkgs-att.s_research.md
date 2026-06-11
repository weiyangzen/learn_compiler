# Research: sources/llvm-project/llvm/test/MC/X86/lkgs-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/lkgs-att.s`
Purpose: encoding coverage for the `lkgs` instruction in AT&T syntax, including register and varied memory forms, plus rejection on `i386`. Important config: `--show-encoding`, `ERROR-COUNT-8`, and large/small displacements with RIP-relative and scaled-index addressing. Integration role: validates instruction-table availability and 64-bit gating; risk is wrong opcode/prefix selection or accidental 32-bit acceptance.
