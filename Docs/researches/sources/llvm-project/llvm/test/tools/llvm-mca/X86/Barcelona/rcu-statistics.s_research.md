# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/rcu-statistics.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/rcu-statistics.s`
Retire-focused test (`-retire-stats`) using one long-latency `sqrtps` followed by many dependent `addps` instructions. The integration role is RCU/ROB accounting, not port pressure: it checks retire-rate distribution, max ROB occupancy, and average ROB usage under a single dependency chain.
