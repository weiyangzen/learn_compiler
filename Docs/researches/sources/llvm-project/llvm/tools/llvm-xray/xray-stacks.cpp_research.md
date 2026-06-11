# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-stacks.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-stacks.cpp`
Purpose: implements `llvm-xray stack`, aggregating call-stack-shaped timing/count data across one or more traces.

Important symbols/configuration:
- CLI flags support multiple inputs, `-keep-going`, `-instr_map`, per-thread vs aggregated threads, `-all-stacks`, output format (`human`/`flame`), and aggregation type (`time` or `count`).
- `StackTrieNode = TrieNode<StackDuration>`; each node stores `TerminalDurations` and `IntermediateDurations`.
- `StackTrie::accountRecord` reconstructs trie paths from enter/exit records and deduces whether an unwind duration should count as terminal or intermediate based on `wasLastRecordExit`.
- Printing paths include top-stack reports and flamegraph-compatible semicolon stacks.

Dependencies/integration:
- Uses `trie-node.h`, `FuncIdConversionHelper`, instrumentation maps, and trace loading.
- Thread aggregation relies on `mergeTrieNodes`, assumed from the trie support header.

Risks:
- No explicit timestamp ordering check; bad traces may still be aggregated into misleading durations.
- Exit handling can partially recover unmatched exits but still returns `ENTRY_NOT_FOUND`.
- `StacksOutputFormat` is validated only against `DumpAllStacks`, but the format parameter is not used to switch behavior inside `printAll`; output is always flamegraph-style in that path.
- Aggregated values mix raw cycle counts unless callers know the trace frequency externally; no normalization step is present.

Study notes:
- This file contains the richest call-stack analysis logic in the subset and is a good entry point for understanding stack-sensitive aggregation beyond flat per-function stats.
