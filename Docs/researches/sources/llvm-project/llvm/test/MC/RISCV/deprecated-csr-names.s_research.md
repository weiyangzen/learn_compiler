# Research: sources/llvm-project/llvm/test/MC/RISCV/deprecated-csr-names.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/deprecated-csr-names.s`
- Purpose: verifies deprecated CSR aliases still assemble to canonical CSR numbers/names and produce warnings.
- Important symbols/config: covers `sbadaddr -> stval`, `mbadaddr -> mtval`, and `sptbr -> satp`, checking both name-based and numeric-CSR spellings. `CHECK-WARN` locks warning text.
- Dependencies/integration: exercises assembler CSR alias tables, warning machinery, and disassembler canonicalization.
- Risks/study notes: this is compatibility coverage. The key behavior is “accept with warning, encode canonically, disassemble canonically,” not preserve deprecated spellings.
