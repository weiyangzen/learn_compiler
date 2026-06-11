# Research: sources/perfetto/tools/protoc_helper.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/protoc_helper.py`
- Purpose: convenience wrapper around `protoc --encode/--decode` for Perfetto trace-related protos.
- Important symbols/config: positional `encode_or_decode`; `--proto_name` defaults to `TraceConfig`; hardcoded proto inputs are `trace_config.proto` and `trace.proto`; type name is assembled as `perfetto.protos.<ProtoName>`.
- Dependencies/integration: depends on external `protoc` and repository proto layout under `protos/perfetto/...`; stdin/stdout defaults make it shell-pipeline friendly.
- Risks/study notes: file handles opened for non-stdin/stdout paths are not explicitly closed; only the two listed proto roots are supplied, so other message types require imports to resolve transitively from those files.
