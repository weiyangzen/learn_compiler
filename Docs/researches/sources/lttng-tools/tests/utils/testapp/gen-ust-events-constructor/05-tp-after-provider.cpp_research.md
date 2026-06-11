# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/05-tp-after-provider.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/05-tp-after-provider.cpp`
**Purpose:** C++ variant of the same cross-unit “after provider” constructor/destructor test, plus a global object trace emitter. **Key symbols:** constructor/destructor functions and `Obj g_obj_across_units_after_provider`. **Deps/integration:** uses `obj.h` and `tp.h`; combines C++ object lifetime events with plain constructor/destructor callbacks. **Risks/study:** same init-order sensitivity as other constructor tests, with added C++ static object lifetime effects.
