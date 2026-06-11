# Research: sources/perfetto/src/profiling/memory/malloc_interceptor_bionic_hooks.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/malloc_interceptor_bionic_hooks.cc`
- Purpose: implements the Android/bionic malloc hook surface used by heapprofd to intercept allocations and report them through `AHeapProfile_*`.
- Important symbols/config: exported `heapprofd_*` C ABI functions, atomic `g_dispatch`, `ProfileDisabledCallback`, global `g_heap_id`, wrappers like `heapprofd_malloc`, `heapprofd_free`, `heapprofd_reallocarray`.
- Dependencies/integration: tightly coupled to bionic hook ABI (`MallocDispatch`, `android_mallopt`, `<private/bionic_malloc_dispatch.h>`), `perfetto/heap_profile.h`, and local `wrap_allocators.*`; initialization installs backing allocator pointers and starts/stops sessions.
- Risks/study notes: relaxed atomic access relies on bionic’s stronger surrounding synchronization; several legacy leak-info APIs are stubbed out; free/report ordering is intentional to avoid address reuse races.
