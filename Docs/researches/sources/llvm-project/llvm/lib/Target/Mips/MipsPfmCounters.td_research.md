# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsPfmCounters.td

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsPfmCounters.td`
Minimal TableGen declaration of hardware performance counters, binding `CpuCyclesPfmCounter` as the default cycle counter for MIPS. It plugs into LLVM’s generic `PfmCounter`/`ProcPfmCounters` infrastructure; there is little local logic, so the main study note is that current visible support is only a default cycles counter, not a richer event catalog.
