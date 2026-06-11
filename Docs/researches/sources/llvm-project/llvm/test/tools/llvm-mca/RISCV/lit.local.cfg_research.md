# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/lit.local.cfg

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/lit.local.cfg`
- Purpose: local `lit` gating for the RISC-V `llvm-mca` test directory.
- Important symbols/config: if `'RISCV'` is absent from `config.root.targets`, the directory is marked unsupported.
- Dependencies/integration: depends on LLVM test infrastructure populating `config.root.targets`; it prevents irrelevant failures on builds without RISC-V backend support.
- Risks/study notes: the check is intentionally narrow and directory-scoped. If target naming in lit config changes, this file can silently disable or enable the whole test subtree incorrectly.
