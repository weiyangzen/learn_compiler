# Research: sources/perfetto/src/trace_processor/util/simple_json_serializer.h

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/simple_json_serializer.h`
- Purpose: public high-level JSON serialization API using nested callbacks for values, objects, and arrays.
- Important symbols: `SerializeJson`, `JsonDictSerializer::{AddNull/AddBool/AddInt/AddUint/AddDouble/AddString/AddDict/AddArray/Add}`, `JsonArraySerializer::{Append...}`, and rvalue-only `JsonValueSerializer::{Write...}`.
- Dependencies: exposes `JsonSerializer` only indirectly by including its header and storing a reference internally.
- Integration role: ergonomic builder for callers producing structured JSON in one expression, especially when nesting is dynamic or conditionally assembled.
- Risks: because serializers are non-copyable wrappers around a shared `JsonSerializer&`, misuse after callback boundaries would be invalid though the API shape discourages it; no pretty-print configuration is exposed here, so callers get whatever the default `JsonSerializer` constructor does.
- Study notes: the rvalue-qualified `JsonValueSerializer` API nudges callers into one-shot writes and avoids ambiguous reuse of a partially written value.
