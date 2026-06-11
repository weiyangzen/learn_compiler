# Research: sources/llvm-project/llvm/test/MC/RISCV/xqci-fixups.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqci-fixups.s`
Purpose: verifies Qualcomm fixups resolve in-assembler when possible. Important symbols/config: `qc.e.beqi`, `qc.e.j`, `qc.e.li`, `qc.li`, absolute symbol `abs_sym = 8`, and expectation that no `R_RISCV` relocations remain. Dependencies/integration: tests fixup application, constant folding, and large-distance branch/jump resolution; risk/study note: relocation absence is the key observable.
