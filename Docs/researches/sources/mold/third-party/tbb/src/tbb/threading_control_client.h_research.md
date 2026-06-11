# Research: sources/mold/third-party/tbb/src/tbb/threading_control_client.h

Source group: `group-007408-cecba3983e36`
Grouped report: `Docs/researches/groups/group-007408-cecba3983e36_research.md`

## `sources/mold/third-party/tbb/src/tbb/threading_control_client.h`
- Purpose: tiny value object bundling the two backend-specific client handles required for a scheduler client to participate in threading control.
- Important symbols: `threading_control_client(pm_client*, thread_dispatcher_client*)` asserts both pointers are non-null; `get_pm_client()` and `get_thread_dispatcher_client()` expose raw pointers for registration, demand adjustment, and destruction paths.
- Dependencies: forward declarations of `pm_client` and `thread_dispatcher_client`, plus `oneapi/tbb/detail/_assert.h` for `__TBB_ASSERT`.
- Integration role: returned by `threading_control_impl::create_client()` and later consumed by publish/demand/destroy routines so permit management and dispatcher tracking stay paired.
- Risks and study notes: it is a shallow wrapper with default copy/assignment and raw-pointer ownership left elsewhere, so lifetime discipline is external; there is no const API, ownership marker, or null-state validation beyond constructor-time asserts.
