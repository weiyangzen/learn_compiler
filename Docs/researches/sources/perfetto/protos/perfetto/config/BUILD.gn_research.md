# Research: sources/perfetto/protos/perfetto/config/BUILD.gn

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/BUILD.gn`
- Purpose: top-level GN target for core tracing config protos.
- Important configuration: depends on many config subpackages plus `common` and `semantic_type`; sources include Chrome, ETW, interceptor, stress/test, and main `trace_config.proto`; generates descriptor `config.descriptor` rooted at `trace_config.proto`.
- Integration role: central schema bundle for trace configuration across platforms and subsystems.
- Risks: descriptor generation visibility is restricted to `src/proto_utils:gen_cc_config_descriptor`, so some consumers depend on GN-level access control.
