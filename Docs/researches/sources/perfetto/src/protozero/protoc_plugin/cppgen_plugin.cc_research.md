# Research: sources/perfetto/src/protozero/protoc_plugin/cppgen_plugin.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/protoc_plugin/cppgen_plugin.cc`
Purpose: protoc plugin generating standalone C++ object wrappers (`.gen.h/.gen.cc`) that can parse, mutate, serialize, and preserve unknown fields. Important symbols: `CppObjGenerator`, `GetCppType`, `GetProtozeroSetter`, packed-buffer helpers, enum/class generation, `ParseFromArray`, `Serialize`, `_has_field_` bitset, lazy-field raw storage, and unknown-field passthrough. Risks/integration: rejects explicit proto defaults, groups, and lazy non-message/repeated fields; packed zigzag fields are hard-failed; generated bitset size scales with max field number; generator stores option state in `mutable` members inside a `const Generate`, which is fine for protobuf’s normal single-call flow but not obviously thread-safe if reused concurrently.
