# Research: sources/perfetto/protos/third_party/pprof/profile.proto

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/pprof/profile.proto`
Purpose: vendored pprof profile schema under `perfetto.third_party.perftools.profiles`, used to represent sampled stack/profile data without clashing with other pprof copies.

Important symbols/configuration: `Profile` is the root with `sample_type`, `sample`, `mapping`, `location`, `function`, and `string_table`; `Sample` links stacks via `location_id`; `Mapping` models loaded binaries; `Location` and `Line` encode symbolized/inlined frames; `Function` stores names/source info; `Label` adds per-sample metadata. Java options generate `com.google.perftools.profiles.ProfileProto`.

Dependencies/integration: self-contained proto3 schema, but many fields are indices into `string_table` and IDs into other repeated messages. The comments define strict relational invariants that downstream parsers/pretty-printers must honor.

Risks/study notes: correctness depends on ID/index consistency (`string_table[0] == ""`, nonzero IDs unique, `mapping_id`/`function_id`/`location_id` resolvable). `drop_frames`/`keep_frames` are regex string-table indices, not inline strings. Comments also specify gzip-compressed on-disk serialization, which is format-level behavior not enforced by proto syntax.
