# Research: sources/mold/third-party/mimalloc/src/os.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/os.c`
Purpose: OS-facing memory policy layer above platform primitives, responsible for page sizing, alignment strategy, commit/decommit/reset/protect behavior, huge-page reservation, and NUMA discovery.

- `mi_os_mem_config` caches OS capabilities such as page size, large page size, overcommit, partial-free support, and virtual-reserve support; `_mi_os_init` fills it via `_mi_prim_mem_init`.
- Allocation policy helpers include `_mi_os_good_alloc_size`, `_mi_os_use_large_page`, and `_mi_os_get_aligned_hint`; the hint path reserves a high-address range for aligned mappings on capable 64-bit systems.
- Primitive allocation/free wrappers are `mi_os_prim_alloc_at`, `mi_os_prim_alloc`, `mi_os_prim_alloc_aligned`, and `mi_os_prim_free`; they update global stats and isolate platform error handling.
- Public allocator-facing entry points are `_mi_os_alloc`, `_mi_os_alloc_aligned`, `_mi_os_alloc_aligned_at_offset`, `_mi_os_free`, and `_mi_os_free_ex`, using `mi_memid_t` to preserve base pointer and commitment details.
- Page-state operations are `_mi_os_commit`, `_mi_os_commit_ex`, `_mi_os_decommit`, `_mi_os_reset`, `_mi_os_purge_ex`, `_mi_os_protect`, and `_mi_os_unprotect`; they all page-align ranges before delegating to `_mi_prim_*`.
- Huge-page support is specialized: `_mi_os_alloc_huge_os_pages` reserves contiguous 1 GiB pages one-at-a-time with timeout/partial-success handling, while `mi_os_free_huge_os_pages` frees per-page.
- NUMA helpers cache `_mi_numa_node_count`, honor `mi_option_use_numa_nodes`, and fall back to primitive OS detection.
- Integration role: this is the allocator’s portability boundary between generic page/segment logic and OS-specific `prim/*` backends.
- Dependencies are pervasive: option system, stats, random/default heap for hint randomization, timing, primitive allocation APIs, and memid encoding.
- Risk: `_mi_os_free_ex` has a suspicious branch `if (csize==0) { _mi_os_good_alloc_size(size); }` that computes and discards the rounded size; if not set elsewhere, zero-sized `memid.mem.os.size` metadata could lead to incorrect free accounting or behavior.
- Risk: partial decommit/commit semantics vary by platform, so `still_committed` and `memid.mem.os.base` must stay consistent with lower layers; alignment fallback paths are particularly delicate on Windows.
- Study note: read this together with a platform `prim.c` to understand what “commit”, “reset”, and “huge pages” mean per OS.
