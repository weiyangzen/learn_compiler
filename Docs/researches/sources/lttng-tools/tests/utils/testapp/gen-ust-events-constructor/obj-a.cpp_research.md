# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj-a.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj-a.cpp`
**Purpose:** C++ object constructors/destructors that emit tracepoints for both the base provider and the static-archive provider. **Key symbols:** `Obj::{Obj,~Obj}` emit `tp` events; `Obja::{Obja,~Obja}` emit `tp_a` events. **Deps/integration:** binds object lifetime to trace emission through `obj-a.h`, `tp-a.h`, and `tp.h`; used by archive-mode mains/tests. **Risks/study:** constructor/destructor event emission happens inside object lifetime code, so failures here can indicate provider readiness or teardown ordering problems.
