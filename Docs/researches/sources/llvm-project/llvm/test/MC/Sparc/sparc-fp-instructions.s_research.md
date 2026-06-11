# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-fp-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-fp-instructions.s`
Purpose: broad floating-point ISA coverage for SPARC V9. It checks conversions between int/single/double/quad/xword, unary ops, arithmetic, compares with and without `%fcc2`, high FP registers (`%f32+`), and FP memory operands including `%fq`; risk is aliasing between double/quad register numbering and V9-only register space.
