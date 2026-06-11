# Research: sources/llvm-project/llvm/test/MC/MachO/variable-exprs.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/variable-exprs.s`
Purpose: exercises Mach-O variable aliases, section-relative expressions, undefined extern aliases, and cross-section subtraction on both i386 and x86_64. Important symbols/configuration: aliases `b = a`, `e = a + 4`, `f = g`, extern-facing `d2 = d`, `d3 = d + 4`, and `Lt0_x = Lt0_a - Lt0_b`; the checks distinguish 32-bit generic reloc/addend folding from 64-bit unsigned relocations. Integration role: high-value regression coverage for expression lowering and symbol typing (`Section`, `Indirect`, `Undef`); risk is wrong relocation kind, wrong symbol flags, or incorrectly folding non-absolute expressions.
