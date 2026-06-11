# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj.h`
**Purpose:** declarations for `Obj` and `Objso`, the shared-library test RAII types. **Key symbols:** both structs store a message pointer and expose ctor/dtor only. **Deps/integration:** consumed by `obj.cpp` and constructor-order test mains. **Risks/study:** bare interface keeps attention on object lifetime, not data handling.
