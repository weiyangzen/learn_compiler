# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_descriptors.h

Source group: `group-007507-fe87a19711e0`
Grouped report: `Docs/researches/groups/group-007507-fe87a19711e0_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_descriptors.h`
Purpose: small ABI/header for the generated ftrace descriptor table. It defines the data structures used to describe event schemas without depending on full proto-generated classes.

Important symbols/configuration:
- `using ProtoSchemaType = protozero::proto_utils::ProtoSchemaType;`
- `kMaxFtraceEventFields = 32`: hard cap for per-event field id space; comment states the code assumes no ftrace event uses field ids `>= 32`.
- `struct FtraceFieldDescriptor { const char* name; ProtoSchemaType type; };`
- `struct FtraceMessageDescriptor { const char* name; size_t max_field_id; FtraceFieldDescriptor fields[kMaxFtraceEventFields]; };`
- Lookup API: `GetMessageDescriptorForId`, `GetMessageDescriptorForName`, `GetDescriptorsSize`.

Dependencies and integration role:
- Depends on `perfetto/ext/base/string_view.h` and `perfetto/protozero/proto_utils.h`.
- Designed for linker/static initialization; comments explicitly note no constructors and generated aggregate initialization in the `.cc`.

Risks:
- The `kMaxFtraceEventFields` invariant is a hard protocol assumption; newer schemas exceeding it would break generation/parsing.
- Raw `const char*` and fixed arrays keep this header lightweight, but make it easy to rely on null sentinels and manual bounds discipline.
- APIs return mutable pointers even though the backing data is effectively static; callers could theoretically mutate shared descriptor state.

Study notes:
- The comments explain the architectural intent clearly: schema-driven generic parsing in `proto_trace_parser.cc`-style code while avoiding the full proto library footprint.
