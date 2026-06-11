# Research: sources/perfetto/protos/perfetto/config/interceptors/BUILD.gn

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/interceptors/BUILD.gn`
GN proto-library target for interceptor-specific configs. It depends on `../../common:@TYPE@` and builds `console_config.proto`, with Perfetto build helper imports. Integration role is ensuring console interceptor config types are generated with access to shared common protos. Risk is build dependency coupling rather than runtime behavior.
