# Research: sources/sysprof/src/sysprof/sysprof-memory-callgraph-view.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-memory-callgraph-view.c`
Purpose: memory-specialized subclass of `SysprofCallgraphView` that augments callgraph nodes with allocation sizes and configures sorters/progress columns. Important symbols: `AugmentMemory { size, total }`; `augment_memory()` adds allocation size to current node and ancestors; fraction helpers compute self/total percentages against root totals; `load()` installs sorter callbacks for callers/descendants/functions and defaults all views to descending total. Dependencies: generic callgraph view/node/frame/symbol APIs, `SysprofDocumentAllocation`, custom progress cell widget. Integration role: renders memory callgraph analysis from allocation traces. Risks/study notes: negative allocation sizes are clamped to zero; sort comparators divide by `root->total` without guarding zero, unlike the display helpers.
