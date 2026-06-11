# Research: sources/perfetto/protos/perfetto/config/protovm/protovm_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/protovm/protovm_config.proto`
Minimal config schema with one knob, `ProtoVmConfig.memory_limit_kb`. No imports or nested messages, so it is a narrow ABI surface for a ProtoVM-related data source/component. Risk is mostly semantic drift: all behavior is hidden in consumers because the schema itself carries no validation or units beyond the field name.
