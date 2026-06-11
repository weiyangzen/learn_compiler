# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main-a.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main-a.cpp`
**Purpose:** main program for static-archive constructor/provider tests in C++. **Key symbols:** constructor/destructor wrappers using provider `tp_a_c`, global `Obja g_obja_static_archive`, local `Obj`/`Obja` instances, and `tracepoint(tp, main)`. **Deps/integration:** consumes `obj-a.h`, `tp-a.h`, `tp-a_c.h`, and `tp.h`, demonstrating mixed use of base tracepoints plus archive-provided probe/provider pairs. **Risks/study:** confirms archive-linked probes are callable from constructors and object ctors; useful to compare with the shared-library `main.cpp`.
