# Research: sources/mold/third-party/mimalloc/include/mimalloc/types.h

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc/types.h`
- Central internal ABI/type header for mimalloc. It defines build-mode knobs, size-class geometry, and the core structs that all allocator code shares: `mi_page_t`, `mi_segment_t`, `mi_heap_t`, `mi_tld_t`, `mi_subproc_t`, `mi_memid_t`, commit masks, page queues, and span queues.
- Important configuration macros are compile-time policy switches: `MI_SECURE`, `MI_DEBUG`, `MI_GUARDED`, `MI_PADDING`, `MI_ENCODE_FREELIST`, and pointer/size derived constants such as `MI_SEGMENT_SHIFT`, `MI_SMALL_PAGE_SHIFT`, `MI_MEDIUM_PAGE_SHIFT`, `MI_MAX_ALIGN_GUARANTEE`, `MI_BLOCK_ALIGNMENT_MAX`, `MI_MAX_ALLOC_SIZE`.
- Dependencies are low-level and pervasive: `<mimalloc-stats.h>` for statistics structs, `"atomic.h"` for `_Atomic`, and standard integer/size headers. This file is effectively the shared contract between `alloc`, `free`, `heap`, `arena`, and segment/page code.
- Integration role is layout-sensitive: several comments call out “must be first field” or size assumptions used by fast paths and page/segment lookup code. Struct field order is part of allocator behavior, not just style.
- Risks/study notes: visible compile-time typo `MI_SEGMENT_SLIZE_SIZE` in the `MI_MAX_ALLOC_SIZE` guard looks suspicious and would be a hard failure unless defined elsewhere. There are also strong assumptions about pointer size, bin count (`MI_BIN_HUGE == 73U`), and bitfield/atomic layout that make this header ABI-fragile across ports.
