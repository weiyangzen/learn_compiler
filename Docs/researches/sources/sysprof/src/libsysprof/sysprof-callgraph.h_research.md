# Research: sources/sysprof/src/libsysprof/sysprof-callgraph.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph.h`
- Purpose: public API surface for callgraph navigation, filtering, augmentation, descendants, and per-frame helpers.
- Important symbols/config: defines `SysprofAugmentationFunc`, `SysprofCallgraphCategory`, and `SysprofCallgraphFlags`.
- Dependencies/integration: central analysis API layered on top of `SysprofDocument`, `SysprofSymbol`, and `GListModel`.
- Risks/study notes: category enum values are part of public API, while `SYSPROF_CALLGRAPH_CATEGORY_LAST` is explicitly not ABI.
