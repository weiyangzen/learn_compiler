# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVPfmCounters.td

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPfmCounters.td`
- Purpose/integration: TableGen description of RISC-V hardware performance counters for perf-style tooling metadata.
- Key symbols/config: `CpuCyclesPfmCounter : PfmCounter<"CYCLES">`, `DefaultPfmCounters` setting `CycleCounter`, and `PfmCountersDefaultBinding<DefaultPfmCounters>`.
- Risks/study notes: currently exposes only cycles; any richer PMU modeling must be added elsewhere. This is backend metadata, not executable pass logic.
