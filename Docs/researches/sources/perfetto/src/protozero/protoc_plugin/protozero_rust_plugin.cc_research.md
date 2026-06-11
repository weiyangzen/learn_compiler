# Research: sources/perfetto/src/protozero/protoc_plugin/protozero_rust_plugin.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/protoc_plugin/protozero_rust_plugin.cc`
Purpose: protoc plugin generating Rust macro invocations (`.pz.rs`) for enums, messages, and extensions. Important configuration: `wrapper_namespace`, `path_strip_prefix`, `invoker`, `external_crate`, and `local_files`; generation uses `pb_enum!`, `pb_msg!`, and `pb_msg_ext!`, with formatting heuristics for short vs multiline enums. Risks/integration: weak imports and groups are unsupported, imports can switch between `crate::` and an external crate based on `local_files`, and `path_add_prefix_` is parsed but unused in visible code, which looks like an incomplete option path.
