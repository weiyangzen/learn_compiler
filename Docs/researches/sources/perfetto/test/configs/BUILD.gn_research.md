# Research: sources/perfetto/test/configs/BUILD.gn

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/BUILD.gn`
Purpose: GN action that compiles text `.cfg` test configs into protobuf payloads via `protoc_helper.py encode`. Important configuration: `action_foreach("configs")`, `protoc_target`, per-source output as `$root_out_dir/{{source_file_part}}.protobuf`, and host-specific `protoc` path resolution with optional `.exe`. Dependencies: `../../protos/perfetto/trace:non_minimal_source_set`, host `protoc`, and the helper script. Integration role: build-time bridge from human-readable trace configs to binary fixtures used by tests/tools. Risk/study note: the listed `sources` are only the configs encoded by this target; several visible config files in this prompt are not listed here, so they may be used differently or not emitted by this target.
