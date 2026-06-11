# Research: sources/mold/third-party/zstd/lib/common/threading.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/threading.c`
- Purpose/role: platform glue for `threading.h`, primarily providing a Windows pthread-like wrapper around `_beginthreadex`, condition variables, and join semantics, plus debug-mode heap-backed mutex/condvar wrappers for POSIX. `g_ZSTD_threading_useless_symbol` prevents empty TU warnings.
- Risks/study notes: Windows thread creation carefully synchronizes argument handoff so the stack-allocated startup struct is safe, which is the main correctness detail here. POSIX debug wrappers intentionally allocate synchronization objects indirectly so misuse is more visible under crashes or sanitizers.
