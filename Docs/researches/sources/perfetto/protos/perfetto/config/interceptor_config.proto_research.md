# Research: sources/perfetto/protos/perfetto/config/interceptor_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/interceptor_config.proto`
Defines `InterceptorConfig`, importing `interceptors/console_config.proto`. Key fields are interceptor `name` and optional `console_config`; comments explain it diverts SDK trace packets to alternate sinks. Integration role is cross-cutting rerouting from normal trace buffers to registered interceptors. Risk is support asymmetry: comments note only Perfetto SDK-registered data sources are expected to honor interception.
