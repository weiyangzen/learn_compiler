# Research: sources/llvm-project/llvm/lib/Target/X86/X86PfmCounters.td

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86PfmCounters.td`
- `Purpose:` TableGen description of hardware performance-counter presets for many X86 CPUs, including default cycle/uop counters, issue-port groupings, and validation counters.
- `Important symbols/config:` reusable counters like `UnhaltedCoreCyclesPfmCounter`, `UopsIssuedPfmCounter`; default validation counter lists for Intel/AMD; many `ProcPfmCounters` definitions and `PfmCountersBinding<cpu, ...>` associations.
- `Dependencies:` TableGen classes such as `PfmCounter`, `ProcPfmCounters`, `PfmIssueCounter`, `PfmValidationCounter`, `PfmCountersBinding`.
- `Integration role:` provides microarchitecture-specific perf-counter metadata for tooling or analysis layers that need standardized counter names by CPU string.
- `Behavioral highlights:` Intel definitions often add port-level issue counters and validation events; AMD definitions vary by family; there is an explicit empty X86 default, so bindings are opt-in by CPU model.
- `Risks:` string names encode external perf-event syntax and are fragile against libpfm/perf naming differences. Coverage is selective; unsupported or renamed CPU strings fall back to no default counters.
- `Study notes:` the file is best read as data, not logic. Compare per-family issue-counter names to infer how LLVM groups execution resources for performance validation.
