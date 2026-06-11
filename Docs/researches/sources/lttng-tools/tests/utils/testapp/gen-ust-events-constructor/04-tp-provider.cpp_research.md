# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/04-tp-provider.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/04-tp-provider.cpp`
**Purpose:** same-translation-unit constructor/destructor ordering test around provider creation. **Key symbols:** GNU `constructor`/`destructor` functions, `Obj g_obj_same_unit_*`, `TRACEPOINT_CREATE_PROBES`, and tracepoints `constructor_c_same_unit_before_provider` / `after_provider`. **Deps/integration:** pulls in `obj.h`, defines probes from `tp.h`, then emits events before and after provider inclusion to exercise UST initialization sequencing. **Risks/study:** behavior depends on compiler/linker init ordering; study how attribute constructors and global C++ object construction interleave.
