# Research: sources/perfetto/protos/perfetto/config/ftrace/BUILD.gn

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/ftrace/BUILD.gn`
GN proto-library target for ftrace config protos. It packages `frozen_ftrace_config.proto` and `ftrace_config.proto` under a templated `@TYPE@` target using Perfetto build helpers. Integration role is build-time source aggregation for one of the core data-source config families. Risk is low; changes mainly affect generated proto availability.
