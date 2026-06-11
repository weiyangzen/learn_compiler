# Research: sources/lttng-tools/src/bin/lttng-sessiond/ctf2-trace-class-visitor.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ctf2-trace-class-visitor.cpp`
- Purpose: serializes in-memory trace class/type metadata into CTF 2 JSON text fragments.
- Important symbols: `type_visitor` converts each `trace::type` subclass into the corresponding CTF 2 field-class object; `trace_class_visitor::_append_metadata_fragment()` prefixes fragments with ASCII record separator `\x1e`; `visit()` overloads emit `preamble`, `trace-class`, `clock-class`, `data-stream-class`, and `event-record-class` fragments.
- Dependencies: trace model types from `field.hpp`, `event-class.hpp`, `stream-class.hpp`, `trace-class.hpp`, UUID utilities, `nlohmann::json`, and exception/assert helpers.
- Integration role: this is the metadata backend for emitting sessiond’s trace model as CTF 2, likely for metadata streams or export paths.
- Risks: many `abort()` paths assume enum exhaustiveness; JSON schema correctness depends on exact string literals and ordering; `_append_metadata_fragment()` builds a temporary string from JSON dump and `c_str()`, safe only because it is immediately materialized into `std::string`.
- Study notes: the visitor shows the authoritative mapping from internal trace field model to CTF 2 schema vocabulary, including roles, field locations, variant choices, and log-level attribute encoding.
