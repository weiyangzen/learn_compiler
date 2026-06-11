# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzbkb-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbkb-valid.s`
Purpose: Positive coverage for crypto-focused bitmanip subset `Zbkb`.
Important symbols/configuration: Requires `+zbkb`; covers rotates, `andn/orn/xnor`, `pack`, `packh`, and `brev8`.
Dependencies/integration: Shows overlap between `Zbkb` and instructions also present in broader `Zbb`.
Risks/study notes: Useful for studying subset relationships: not all tested mnemonics are unique to crypto, but LLVM must accept them under this narrower feature too.
