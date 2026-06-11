# Research: sources/mold/third-party/mimalloc/src/prim/wasi/prim.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/wasi/prim.c`
Purpose: WASI/WebAssembly primitive backend using `sbrk` or `memory.grow`, with no real VM controls.

- `_mi_prim_mem_init` mirrors Emscripten/WASM constants: 64 KiB pages, 16-byte granularity, no overcommit, no partial free, no virtual reserve.
- `_mi_prim_free` is a no-op because the WASI heap cannot shrink.
- Allocation is via `mi_memory_grow` and `mi_prim_mem_grow`; depending on configuration this uses `sbrk` or `__builtin_wasm_memory_grow`.
- Aligned growth is best-effort: it locks, reads current heap end, overgrows enough for alignment, then aligns within the result. If another thread races the grow, it may waste space and fail.
- Commit/decommit/reset/protect are all no-ops; huge pages and NUMA are unsupported.
- Output uses `fputs(stderr)`, env lookup uses guarded `getenv`, and randomness is entirely unavailable (`_mi_prim_random_buf` returns false).
- Integration role: provides just enough primitive API for mimalloc to work in a linear-memory environment without reclaim.
- Risk: aligned allocation can permanently waste memory on races because memory cannot shrink back.
- Risk: no secure randomness means `random.c` will always fall back to weak seeding on this backend.
- Study note: unlike Emscripten, this backend owns memory growth itself rather than delegating to another allocator.
