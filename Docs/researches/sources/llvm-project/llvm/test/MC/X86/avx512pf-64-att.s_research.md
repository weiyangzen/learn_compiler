# Research: sources/llvm-project/llvm/test/MC/X86/avx512pf-64-att.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512pf-64-att.s`
This file tests 64-bit-mode AT&T syntax for AVX512PF gather/scatter prefetch instructions: `vgatherpf{0,1}{dps,dpd,qps,qpd}` and `vscatterpf{0,1}{dps,dpd,qps,qpd}`. Key symbols are the vector-indexed memory operands combining GPR bases with `zmm`/`ymm` index vectors plus required mask registers, with both simple and scaled-index addressing forms like `8(%rcx,%ymm2,2)` and `4(%rcx,%zmm2,2)`. Its role is to protect the specialized MC encoding rules for vector-memory prefetch operations, where the opcode, element size, index vector width, and mask field all matter. Risks: this is a narrow encoding test for 64-bit AT&T syntax only and does not validate any architectural behavior beyond byte emission. Study note: it is useful for seeing the mapping between prefetch flavor names and whether the encoded index vector is `ymm` or `zmm`.
