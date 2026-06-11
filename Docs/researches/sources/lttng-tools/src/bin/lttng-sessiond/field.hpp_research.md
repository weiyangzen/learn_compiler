# Research: sources/lttng-tools/src/bin/lttng-sessiond/field.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/field.hpp`
- Purpose: declares the in-memory type system used by `sessiond` to describe tracer-exposed fields, plus visitors and `fmt` formatters for field locations and enumeration ranges.
- Important symbols: `field_location` encodes a lookup root plus path elements; abstract `type` provides `copy()`, `accept()`, equality, and alignment; concrete subclasses model integers, floats, enums, arrays, blobs, strings, structs, and variants. `field` binds a name to an owned `type`.
- Dependencies/configuration: uses `lttng::make_unique`, `nonstd::optional`, STL containers, and `fmt` specialization patterns kept inside `namespace fmt` for older GCC compatibility. Several comments explicitly preserve GCC 4.8/6/7 workarounds.
- Integration role: this is a schema/ABI description layer for session daemon trace metadata handling, with visitor dispatch as the main extension point and deep-copy semantics to duplicate type graphs safely.
- Risks/study notes: equality and copying rely on each subtype’s `_is_equal()`/`copy()` correctness; `typed_enumeration_type` only permits 64-bit integral mapping types; many objects are immutable after construction, which is good for sharing but makes ownership/lifetime of nested `unique_ptr` trees central when tracing code paths.
