# Research: sources/lttng-modules/include/wrapper/vmalloc.h

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/include/wrapper/vmalloc.h`
Purpose: kernel-version wrapper around `vmalloc_sync_mappings`/`vmalloc_sync_all` and `kvmalloc`-style allocation so LTTng can safely use vmalloc-backed memory in tracing fast paths without recursive page faults. Important symbols: `wrapper_vmalloc_sync_mappings()`, version-gated canary helpers, and `lttng_kvmalloc*`/`lttng_kvfree`; old kernels optionally resolve `__vmalloc_node_range` through kallsyms for NUMA-aware fallback. Dependencies/integration: relies on `lttng/kernel-version.h`, Linux VM/slab headers, `wrapper/kallsyms.h`, and is used by allocator-heavy code such as counters, heap, and ring buffer backends. Risks/study notes: many distro-specific version guards make this easy to regress; `CONFIG_KALLSYMS` absence degrades NUMA behavior and can leave x86 with warning-only protection if symbol lookup fails.
