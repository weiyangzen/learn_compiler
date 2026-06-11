# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/mc-dump.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/mc-dump.s`
Purpose: asserts internal `-debug-only=mc-dump` fragment dumping for relaxable code and alignments. Important configuration is `REQUIRES: asserts` and `-mattr=+relax`; it shows `MCSection` state, data fragments, fixups, and linker-relaxable align fragments around `call ext` and `.p2align 3`. Integration role: internal-debug-format regression for MC developers. Risk/study note: this is tightly coupled to debug output structure, so it is intentionally brittle and high-maintenance.
