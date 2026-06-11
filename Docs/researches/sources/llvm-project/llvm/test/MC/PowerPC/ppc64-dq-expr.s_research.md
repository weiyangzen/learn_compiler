# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-dq-expr.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-dq-expr.s`
Disassembly/relocation test for DS/DQ-style TOC expressions in PPC64 ELFv2-like code, especially `vecA@toc@l` consumed by `lxv` and `vecB@toc@l` by `stxv`. Important symbols are `.TOC.`, `vecA`, `vecB`, and `.localentry`; this guards correct choice of `R_PPC64_TOC16_LO_DS` for vector memory ops.
