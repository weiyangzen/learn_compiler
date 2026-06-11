# Research: sources/mold/third-party/mimalloc/src/prim/emscripten/prim.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/emscripten/prim.c`
Purpose: Emscripten/WebAssembly primitive backend, layering mimalloc on top of `emmalloc` instead of raw `sbrk`/mmap semantics.

- `_mi_prim_mem_init` hardcodes WebAssembly realities: 64 KiB pages, 16-byte allocation granularity, no overcommit, no partial free, no virtual reserve.
- `_mi_prim_alloc` delegates to `emmalloc_memalign`, normalizing alignment to at least 8 bytes; `_mi_prim_free` delegates to `emmalloc_free`.
- Commit/decommit/reset/protect are effectively no-ops, reflecting the lack of meaningful VM controls in this target.
- Huge pages and NUMA are unsupported: `_mi_prim_alloc_huge_os_pages` returns `ENOSYS`, node queries return a single node.
- Output goes to `emscripten_console_error`; env lookup is disabled for code-size reasons; clock uses `emscripten_date_now`.
- Randomness comes from `getentropy`, unlike WASI where it is entirely disabled in this subset.
- Optional pthread integration uses a TLS key to trigger `_mi_thread_done` on thread exit.
- Integration role: supplies the primitive interface expected by `os.c` and higher layers while acknowledging that many VM features simply do not exist in Emscripten.
- Risk: `_mi_prim_commit` always reports `*is_zero = false`, so higher layers cannot rely on zero-fill knowledge for this platform.
- Study note: this backend is intentionally minimal and feature-poor; compare with `prim/wasi/prim.c` for another wasm target with a different growth strategy.
