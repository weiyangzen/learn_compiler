# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzbkx-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbkx-valid.s`
Purpose: Positive coverage for crossbar permutation instructions in `Zbkx`.
Important symbols/configuration: Requires `+zbkx`; tests `xperm8` and `xperm4`.
Dependencies/integration: Minimal scalar encoding/disassembly coverage.
Risks/study notes: The objdump invocations use `--mattr=+zbkx` even though one `llvm-mc` line omits `+`; that asymmetry is worth noting if reproducing commands manually.
