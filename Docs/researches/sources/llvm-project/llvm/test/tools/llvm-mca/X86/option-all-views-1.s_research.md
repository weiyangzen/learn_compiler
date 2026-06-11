# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-all-views-1.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/option-all-views-1.s`
Purpose: master view-selection test. Default output is the normal summary, `-all-views` adds bottleneck analysis, stats, resource pressure, timeline, and average wait times, while `-all-views=false` suppresses all output. Risk: very broad report-surface coverage means frequent churn if output composition changes.
