# Research: sources/mold/third-party/tbb/src/tbb/semaphore.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/semaphore.cpp`
- Purpose: Windows `binary_semaphore` implementation that opportunistically upgrades to SRW lock APIs via dynamic linking, with event-based fallback.
- Important symbols/config: `__TBB_init_binsem`, `__TBB_acquire_binsem`, `__TBB_release_binsem`, `SRWLLinkTable`, `init_concmon_module`, and `concmon_module_inited`. If SRW functions load, ctor does an extra `P()` to move the SRW-backed primitive into the expected initial state.
- Dependencies/integration/risk: depends on `semaphore.h`, `dynamic_link.h`, `tbb_misc.h`, Windows primitives, and `atomic_do_once`. Integration role is low-level support for `binary_semaphore` users such as monitors. Risk: behavior differs between fallback/event and SRW modes, so constructor/destructor paths are asymmetric.
