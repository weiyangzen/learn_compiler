# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCPfmCounters.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPfmCounters.td`
- Purpose: TableGen description of default PowerPC perf counter bindings.
- Key symbols: `CpuCyclesPfmCounter` maps the logical cycle counter to `"CYCLES"`. `DefaultPfmCounters` sets `CycleCounter = CpuCyclesPfmCounter`. `PfmCountersDefaultBinding<DefaultPfmCounters>` installs it as the backend default.
- Dependencies: Relies on generic `PfmCounter`, `ProcPfmCounters`, and default-binding TableGen machinery defined elsewhere.
- Integration role: Feeds generated target metadata so tooling/codegen layers can name the PowerPC cycle counter consistently.
- Risks/study notes: Very small surface area; the main risk is drift between the string `"CYCLES"` and whatever the target perf tooling actually expects.
