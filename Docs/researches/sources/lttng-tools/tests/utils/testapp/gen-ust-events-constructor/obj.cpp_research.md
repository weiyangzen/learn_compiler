# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj.cpp`
**Purpose:** shared-library-mode C++ lifetime emitters. **Key symbols:** `Obj::{Obj,~Obj}` emit base `tp` events, while `Objso::{Objso,~Objso}` emit `tp_so` events. **Deps/integration:** depends on `obj.h`, `tp-so.h`, and `tp.h`; used by shared-library constructor tests. **Risks/study:** mirrors `obj-a.cpp`, so differences isolate archive-vs-shared provider behavior.
