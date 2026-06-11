# Research: sources/llvm-project/llvm/test/DebugInfo/RISCV/lit.local.cfg

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/RISCV/lit.local.cfg`
- Purpose: target gate for RISC-V debug-info tests.
- Important symbols/config: disables the directory unless `"RISCV"` is in `config.root.targets`.
- Dependencies/integration: lit-only control file.
- Risks/study notes: same pattern as other architecture-local configs.
