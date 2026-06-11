# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips1.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips1.s`
Purpose: verifies many legacy MIPS I / pre-r6 encodings and aliases are rejected under `mips64r6`.
Important symbols/configuration: rejects immediate-form aliases like `add ... imm`, branch-likely/trap-style legacy ops, old compare forms (`c.ngl.d`, `c.sf.s`), HI/LO move/mult instructions, and pseudo `sub` immediate aliases.
Dependencies/integration: r6 ISA-pruning regression coverage.
Risks: comments note some instructions (`div/divu`) were re-encoded elsewhere, so this file is intentionally partial.
Study notes: good source for “removed in r6” examples, especially branch-likely and HI/LO-dependent forms.
