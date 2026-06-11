# Research: sources/lttng-tools/src/bin/lttng-sessiond/field.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/field.cpp`
- Purpose: implements most of the in-memory trace field/type system used by trace metadata generation.
- Important symbols: `field_location`, base `type` equality/copy/visitor hooks, concrete types for integers/floats/enums/arrays/blobs/strings/structures, and helper `fields_are_equal()`; `field::get_type()` throws after ownership transfer via `move_type()`.
- Dependencies: `field.hpp`, exception/format helpers, `make_unique`, RTTI/`typeid`, and some GCC-specific template specialization placement rules.
- Integration role: foundational schema model consumed by trace/event/stream classes and serialized by the CTF 2 visitor.
- Risks: equality relies on dynamic type plus subclass `_is_equal()` implementations; many constructors enforce invariants only at runtime; some comparisons/downcasts assume matching dynamic types established earlier; moved-from `field` objects are detectable only by runtime exception.
- Study notes: this file defines the authoritative internal trace type algebra for the visible subset; pair it with `ctf2-trace-class-visitor.cpp` to see how each type maps to emitted metadata.
