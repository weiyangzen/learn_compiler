# Research: sources/lttng-modules/include/wrapper/page_alloc.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/page_alloc.h`
Wrapper around pageblock migration-type helpers whose export/API changed across kernels. It conditionally redefines `get_pfnblock_flags_mask` or `get_pfnblock_migratetype` to wrapper implementations and exposes init hooks.
Important configuration is heavy version gating and dependence on `CONFIG_KALLSYMS`. Risks are macro interposition side effects and runtime lookup/init failure if the underlying kernel symbol is unavailable.
