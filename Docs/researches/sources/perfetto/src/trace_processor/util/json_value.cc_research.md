# Research: sources/perfetto/src/trace_processor/util/json_value.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/json_value.cc`
Purpose: implements a move-only DOM wrapper over `std::variant`, plus parse/serialize adapters built on the custom iterator/parser and serializer. Important symbols are `NullDom`, `Dom` type/constructor/accessor methods, object/array mutation helpers, `Copy`, internal `SerializeValue`, recursive `ParseRecursive`, and top-level `Serialize`/`Parse`. Dependencies are `json_parser.h`, `json_serializer.h`, `StatusOr`, and status macros; integration role is higher-level JSON handling when iterator-style processing is insufficient. Risks/study notes: numeric coercions are permissive, object members are stored in `std::map` so serialization order is key-sorted not insertion-ordered, and root parsing only accepts object/array JSON, not scalar roots.
