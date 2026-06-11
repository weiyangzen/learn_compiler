# Research: sources/perfetto/src/protozero/virtual_destructors.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/virtual_destructors.cc`
Purpose: out-of-line virtual destructor definitions for ABI/link stability.

- Important symbols: `CppMessageObj::~CppMessageObj`, `MessageFinalizationListener::~MessageFinalizationListener`.
- Dependencies: `cpp_message_obj.h`, `message_handle.h`.
- Integration role: provides translation-unit definitions required by virtual classes declared in headers, avoiding weak ODR/linker issues.
- Risks: minimal logic, but removing these definitions could break linkage for users of the virtual interfaces.
- Study notes: this file exists solely for vtable/destructor emission.
