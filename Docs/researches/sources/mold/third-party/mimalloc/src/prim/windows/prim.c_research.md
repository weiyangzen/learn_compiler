# Research: sources/mold/third-party/mimalloc/src/prim/windows/prim.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/windows/prim.c`
Purpose: Windows primitive backend implementing `VirtualAlloc`-based memory management, huge/large page enablement, NUMA queries, process/thread lifecycle hooks, and optional redirection integration.

- `_mi_prim_mem_init` discovers page size/allocation granularity, virtual address bits, physical memory, dynamically binds `VirtualAlloc2`, `NtAllocateVirtualMemoryEx`, NUMA APIs, and enables large pages if options request them.
- Allocation paths are layered: `win_virtual_alloc_prim_once`, `win_virtual_alloc_prim`, and `win_virtual_alloc` add high-address hints, `VirtualAlloc2` alignment, retry-on-OOM behavior, and optional `MEM_LARGE_PAGES`.
- `_mi_prim_alloc`, `_mi_prim_free`, `_mi_prim_commit`, `_mi_prim_decommit`, `_mi_prim_reset`, and `_mi_prim_protect` provide the VM interface expected by `os.c`.
- Huge-page allocation uses `_mi_prim_alloc_huge_os_pagesx`, preferring `NtAllocateVirtualMemoryEx` for 1 GiB nonpaged huge pages and falling back to `VirtualAlloc2`/`VirtualAlloc`.
- NUMA discovery uses modern or legacy Windows APIs depending on availability.
- Output bypasses CRT fragility by writing directly to the console or redirected stderr handle with `WriteConsoleA`/`WriteFile`.
- Randomness prefers BCrypt dynamically, with optional `RtlGenRandom` build-time choice.
- Lifecycle support is extensive: `DllMain` for shared builds, TLS callback section tricks for static builds, and FLS-based thread-finalization fallback for deprecated configurations.
- Shared-library redirection mode (`MI_SHARED_LIB` and not `MI_WIN_NOREDIRECT`) exports `_mi_redirect_entry` and forwards allocator-init/done to an external redirection module.
- Integration role: this is the deepest Windows portability and process-integration layer; it defines both VM semantics and how mimalloc hooks process/thread events on Windows.
- Risk: Windows allocation/free alignment fallback is delicate. `_mi_prim_free` may need to recover `AllocationBase` with `VirtualQuery` if a pointer inside a larger reserved region was returned.
- Risk: OOM retry logic is option-driven and only applies to specific allocation classes; behavior under heavy memory pressure is intentionally nontrivial.
- Study note: if investigating Windows-specific bugs, this file and `os.c` must be read together because metadata such as `memid.mem.os.base` is critical.
