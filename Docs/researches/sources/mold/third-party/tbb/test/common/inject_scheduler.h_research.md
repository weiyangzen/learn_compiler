# Research: sources/mold/third-party/tbb/test/common/inject_scheduler.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/inject_scheduler.h`
Build-time injection header that directly includes internal TBB implementation files for white-box tests. It sets internal macros like `__TBB_BUILD` and `__TBB_SOURCE_DIRECTLY_INCLUDED`, optionally redefines `private`/`protected` as `public`, and includes selected source files such as `dynamic_link.cpp`, `concurrent_monitor.h`, `rml_tbb.cpp`, plus Windows-only `semaphore.cpp`. Integration role is test-only linkage against internals; the obvious risk is brittleness to source layout, private API changes, and macro pollution.
