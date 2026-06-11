# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/integer.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/integer.s`
- Purpose: base input fixture for scalar `I` plus `Zicsr` instructions.
- Important symbols/configuration: covers immediate/register ALU ops, control transfer with local numeric labels, integer loads/stores, and CSR reads/writes using numeric CSR encodings.
- Dependencies and integration: no CHECKs; this is a plain assembly corpus suitable for feeding parsers, assemblers, or template-driven tests.
- Risks and study notes: there is no `M` or bitmanip coverage here, so this file is a minimal scalar baseline rather than a comprehensive integer fixture.
