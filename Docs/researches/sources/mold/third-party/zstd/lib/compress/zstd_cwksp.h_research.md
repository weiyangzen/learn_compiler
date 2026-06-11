# Research: sources/mold/third-party/zstd/lib/compress/zstd_cwksp.h

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_cwksp.h`
- Purpose: implements zstd’s compression workspace arena allocator, packing objects, tables, aligned/init-once buffers, and generic buffers into one reusable allocation.
- Important symbols/configuration: `ZSTD_cwksp`, allocation phases `ZSTD_cwksp_alloc_phase_e`, static-vs-dynamic mode, alignment/redzone constants, reservation helpers like `ZSTD_cwksp_reserve_object()`, `reserve_table()`, `reserve_aligned64()`, `reserve_buffer()`, and lifecycle helpers `ZSTD_cwksp_init()`, `clear()`, `clean_tables()`, `free()`.
- Dependencies: shared allocation/custom-memory APIs, portability/compiler helpers, sanitizer hooks, and zstd internal/debug utilities.
- Integration role: underpins `ZSTD_CCtx` memory ownership and reuse. Compression tables, match state arrays, temporary workspaces, and optional embedded objects all live here, making parameter changes and context reuse cheaper than repeated system allocations.
- Risks: allocation order is strict by design; reserving in the wrong phase fails. Table-validity tracking is subtle because performance depends on reusing uncleared tables safely, while ASAN/MSAN support depends on poisoning/unpoisoning the right regions.
- Study notes: the workspace layout comment is the most important part. After that, track `objectEnd`, `tableEnd`, `tableValidEnd`, `allocStart`, and `initOnceStart`; they define almost all allocator behavior.
