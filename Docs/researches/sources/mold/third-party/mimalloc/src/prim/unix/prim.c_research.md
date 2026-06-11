# Research: sources/mold/third-party/mimalloc/src/prim/unix/prim.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/unix/prim.c`
Purpose: Unix/POSIX primitive backend implementing virtual memory, environment/random access, timing, process info, huge pages, and pthread-based thread teardown.

- `_mi_prim_mem_init` discovers page size and physical memory via `sysconf`, sets 2 MiB as default large page size, detects overcommit, marks partial-free/virtual-reserve support, and may disable transparent huge pages with `prctl`.
- Syscall wrappers (`mi_prim_open/read/close/access`) intentionally bypass libc wrappers on some systems to avoid allocator recursion during initialization.
- `unix_mmap` and `unix_mmap_prim` implement anonymous mapping with alignment hints, BSD/Solaris alignment flags, high-address hinting, large-page flags, and THP/`madvise` follow-up.
- `_mi_prim_alloc`, `_mi_prim_free`, `_mi_prim_commit`, `_mi_prim_decommit`, `_mi_prim_reset`, and `_mi_prim_protect` are the VM core used by `os.c`.
- Huge OS page allocation uses `unix_mmap(..., large_only=true, ...)` plus optional NUMA binding through `mbind` where available.
- NUMA queries are platform-specific: Linux via `getcpu` and `/sys/devices/system/node`, FreeBSD via `cpuset`/`sysctl`, DragonFly via topology sysctls, otherwise trivial single-node fallbacks.
- `_mi_prim_process_info` gathers CPU time, page faults, RSS, and on macOS current RSS through Mach APIs.
- `_mi_prim_getenv` prefers direct `environ` scanning to stay usable before full CRT init; fallback `getenv` mode is guarded by `_mi_preloading()`.
- `_mi_prim_random_buf` uses platform-specific secure sources: `CCRandomGenerateBytes`, `arc4random_buf`, `getrandom` syscall, or `/dev/urandom`.
- Pthread integration mirrors the Emscripten pattern with a TLS key invoking `_mi_thread_done`.
- Risk: large-page and THP behavior is highly OS/configuration dependent; this file contains many graceful fallbacks but also many platform branches that can diverge subtly.
- Risk: `_mi_prim_numa_node_count` on Linux probes node paths with `_mi_snprintf` and `access`, a simple but somewhat ad hoc discovery method.
- Study note: this is the main portability implementation for Linux/BSD/macOS memory semantics; most non-Windows behavior stems from here.
