# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-simple-sorting.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-simple-sorting.yaml`
Purpose: validates sort keys and sort directions in `llvm-xray account`. Important config is two function ids with different counts and latencies, plus CLI coverage for `-s count|min|max|sum` and `-r dsc`. Dependencies are aggregation, sorting, and stable summary rendering. Integration role is output-order correctness; risk is tie-break behavior if sorting implementation changes.
