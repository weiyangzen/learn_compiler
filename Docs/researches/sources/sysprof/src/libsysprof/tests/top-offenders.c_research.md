# Research: sources/sysprof/src/libsysprof/tests/top-offenders.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/top-offenders.c`
- CLI that builds a callgraph from filtered sample frames and prints top-N leaf stack paths by hit count.
- Important logic: `filter_samples()` by PID/TID, `collect_leaf_nodes()` copies root-to-leaf paths, and `augment_cb()` propagates hit counts up the ancestry chain.
- Risks/study notes: path collection skips frames with missing symbol names, which can alter displayed stack depth; comments acknowledge the filtering approach is not optimized.
