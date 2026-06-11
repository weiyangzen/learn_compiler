# Research: sources/sysprof/src/sysprof-diff/sysprof-diff.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-diff/sysprof-diff.c`
- Purpose: compares callgraphs from two captures and prints a hierarchical before/after delta table.
- Important symbols:
  - `load_document()` / `load_callgraph()` wrap async sysprof APIs in `DexFuture`.
  - `Augment` and `augment_cb()` compute per-node self/total sample counts.
  - `diff()` recursively walks two child lists in lexical symbol-name order and prints `BEFORE | AFTER | CHANGE`.
- Dependencies: `libdex`, `sysprof.h`, private callgraph/symbol internals, GLib main loop.
- Integration role: analysis helper for regression/performance comparison between two runs.
- Risks:
  - `diff()` never advances `r_iter` after the equal-name branch, so matching nodes can cause incorrect traversal or infinite looping.
  - ordering assumes child lists are already sorted by symbol name.
- Study notes: tool compares counts only; it does not normalize by total samples or time.
