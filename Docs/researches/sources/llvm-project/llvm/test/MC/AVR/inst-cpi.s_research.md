# Research: sources/llvm-project/llvm/test/MC/AVR/inst-cpi.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-cpi.s`
Purpose: tests `cpi` immediate encoding on high registers and a symbolic immediate `ear`. Important role is verifying the immediate field layout and that symbolic expressions survive assembly input. Disassembly again prints symbolic immediates as zero placeholders.
