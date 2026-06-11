# Research: sources/llvm-project/llvm/test/MC/RISCV/csr-aliases.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/csr-aliases.s`
- Purpose: verifies CSR alias printing for floating-point CSRs (`fcsr`, `frm`, `fflags`) across assembly/disassembly modes and extension availability.
- Important symbols/config: tests both `riscv32` and `riscv64`, with `-mattr=+f`, `+zfinx`, and `-f`, plus objdump with and without `-M no-aliases`. Prefixes separate raw instructions (`CHECK-INST`), alias form (`CHECK-ALIAS`), and feature-sensitive rendering (`CHECK-EXT-F`, `CHECK-EXT-F-OFF`).
- Dependencies/integration: depends on MC CSR name tables and disassembler alias logic knowing when to print `frcsr`, `fscsr`, `fsrm`, `fsrmi`, `frflags`, `fsflags`, and `fsflagsi`.
- Risks/study notes: this test is specifically about presentation, not encoding legality. It captures that identical encodings may print as FP-specific aliases only when FP-style extensions are considered enabled by the disassembler context.
