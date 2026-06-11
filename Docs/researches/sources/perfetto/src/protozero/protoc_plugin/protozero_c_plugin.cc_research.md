# Research: sources/perfetto/src/protozero/protoc_plugin/protozero_c_plugin.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/protoc_plugin/protozero_c_plugin.cc`
Purpose: protoc plugin generating macro-based C API descriptors (`.pzc.h`) for the shared-library/public C surface. Important configuration: path/header-guard rewriting options, `invoker`, deterministic descriptor ordering via custom comparators, and separate handling for packed, primitive, message, and extension fields using `PERFETTO_PB_*` macros. Risks/integration: weak imports and groups are unsupported, guard/path prefix mismatches are fatal, extensions are grouped by wrapper message name rather than native protoc grouping, and `private_imports_` are collected for validation context but not emitted.
