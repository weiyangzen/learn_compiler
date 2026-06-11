# Research: sources/lttng-modules/src/wrapper/page_alloc.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/wrapper/page_alloc.c`
Compatibility wrappers for pageblock flag/migratetype helpers whose signatures and existence changed across kernels.

Important symbols:
`wrapper_get_pfnblock_flags_mask()` has three signature variants depending on kernel version.
`wrapper_get_pfnblock_flags_mask_init()` resolves the symbol with kallsyms.
For kernels >= 6.17, `wrapper_get_pfnblock_migratetype()` / `_init()` resolve and call the new helper instead.

Dependencies and integration:
Requires `CONFIG_KALLSYMS` for the dynamic-resolution path and is used by KMEM-related instrumentation compatibility code.

Risks/study notes:
The version split is sharp: `get_pfnblock_flags_mask()` is removed in 6.17 and replaced by `get_pfnblock_migratetype()`. Callers must choose the right wrapper via headers/macros elsewhere.
