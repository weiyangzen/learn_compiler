# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-private.h`
- Purpose: internal structure definitions for callgraph summaries, nodes, and the full callgraph object.
- Important symbols/config: `SysprofCallgraphNode` stores tree links, summary pointer, augment storage, category bits, top-level flag, and 24-bit count; defines `SYSPROF_CALLGRAPH_CATEGORY_INHERIT`.
- Dependencies/integration: central private contract used by frame, symbol list, descendants model, and category code.
- Risks/study notes: category is bit-packed and count width is limited to 24 bits per node field; heavy internal coupling means layout changes ripple widely.
