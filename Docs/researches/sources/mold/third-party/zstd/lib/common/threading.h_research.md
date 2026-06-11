# Research: sources/mold/third-party/zstd/lib/common/threading.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/threading.h`
- Purpose/role: portability façade that maps zstd’s internal `ZSTD_pthread_*` API to Windows, POSIX, or no-thread stubs depending on `ZSTD_MULTITHREAD` and platform. It defines mutex/condvar/thread types and wrappers differently for normal POSIX versus `DEBUGLEVEL >= 1`.
- Risks/study notes: debug POSIX mode changes types from values to pointers, so code relying on layout assumptions would break; fortunately callers use the abstraction. In non-MT builds there is intentionally no real thread type, reinforcing that higher layers must compile away MT assumptions.
