# Research: sources/sysprof/src/sysprof/sysprof-weighted-callgraph-view.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-weighted-callgraph-view.c`
- Purpose: weighted callgraph UI variant that computes hit/self totals and wires them into sortable column views.
- Important symbols/configuration: private `AugmentWeight { size, total }`; `augment_weight()` updates per-frame and per-symbol summary weights; template callbacks compute fractions/hits for callers, descendants, and functions tabs; custom sorters compare normalized self/total weight.
- Dependencies/integration: extends `SysprofCallgraphView`; depends on private callgraph/frame/symbol augment APIs and UI template `/org/gnome/sysprof/sysprof-weighted-callgraph-view.ui`; uses `SysprofProgressCell` rendering.
- Risks/study notes: fractions divide by `root->total` with no visible zero guard; summary accounting avoids recursive double counting via `seen_symbol()`; sorting functions return ascending order and the loader forces descending sort on load.
