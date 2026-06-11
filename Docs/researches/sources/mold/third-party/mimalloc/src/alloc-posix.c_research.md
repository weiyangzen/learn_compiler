# Research: sources/mold/third-party/mimalloc/src/alloc-posix.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/alloc-posix.c`
- Implements mimalloc-prefixed POSIX/Unix convenience APIs such as `mi_posix_memalign`, `mi_memalign`, `mi_valloc`, `mi_pvalloc`, `mi_aligned_alloc`, `mi_reallocarray`, `mi_reallocarr`, `mi_dupenv_s`, and wide-string duplication helpers.
- Important behaviors: `mi_posix_memalign` preserves `*p` on error, validates natural alignment and power-of-two alignment, and maps failures to `EINVAL`/`ENOMEM`; `mi_aligned_alloc` deliberately relaxes the strict C11 size-multiple-of-alignment rule for compatibility.
- Dependencies are mostly thin wrappers over public mimalloc allocation APIs plus OS helpers like `_mi_os_page_size`, `getenv`, and `_wgetenv`.
- Integration role is compatibility: these functions are used directly by callers and also by the override layer in `alloc-override.c`.
- Risks/study notes: API semantics intentionally diverge from strict standards in a few places for ecosystem compatibility. `mi_cfree` only frees pointers that `mi_is_in_heap_region` recognizes, which is safer for mixed allocators but may silently no-op on foreign pointers.
