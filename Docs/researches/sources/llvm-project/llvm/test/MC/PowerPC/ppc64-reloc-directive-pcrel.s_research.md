# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-reloc-directive-pcrel.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-reloc-directive-pcrel.s`
Purpose: exercises `.reloc` with PC-relative optimization relocation `R_PPC64_PCREL_OPT` around `pld ...@got@pcrel` sequences, including arithmetic expressions in the first and third operands. Important symbols are `.Lpcrel*` labels, `vec`, and functions like `Minimal`, `Plus`, `AlignPLD*`; it also covers variable label assignments like `.Lpcrel101=.-8`. Integration role: this is a layout-sensitive assembler relocation test for Power10 PC-relative GOT loads plus optimization hint relocation placement. Risk/study note: prefixed-instruction alignment NOPs must not break `.reloc` target math; several functions specifically guard that.
