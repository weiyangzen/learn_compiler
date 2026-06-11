# Research: sources/perfetto/protos/perfetto/config/chrome/v8_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/chrome/v8_config.proto`
Defines `V8Config` for `code.v8.dev`. Two booleans, `log_script_sources` and `log_instructions`, control whether trace output includes JS source content and generated code. Integration role is deep VM/JIT introspection. Main risk is explicitly documented trace size explosion and higher sensitivity of captured content.
