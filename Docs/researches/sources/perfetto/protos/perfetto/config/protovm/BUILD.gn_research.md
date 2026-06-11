# Research: sources/perfetto/protos/perfetto/config/protovm/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/protovm/BUILD.gn`
GN wrapper that builds `protovm_config.proto` through `perfetto_proto_library("@TYPE@")`. No deps are declared, so this proto is intentionally standalone. Study note: `@TYPE@` indicates template-driven generation across proto targets; this file is pure build wiring, not logic.
