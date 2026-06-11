# Research: sources/llvm-project/llvm/test/CodeGen/Mips/mips-shf-gprel.s

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/Mips/mips-shf-gprel.s`
- Purpose: regression test that `.sdata` and `.sbss` get correct MIPS section types and `SHF_MIPS_GPREL` flags.
- Key symbols/config: emits `.sdata`/`.sbss` and checks `llvm-readobj -S` output.
- Dependencies/integration: assembler/object-reader ELF flag test for MIPS.
- Risks/study notes: this is binary metadata validation, not instruction codegen.
