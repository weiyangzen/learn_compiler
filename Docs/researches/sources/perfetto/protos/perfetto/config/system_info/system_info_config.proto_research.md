# Research: sources/perfetto/protos/perfetto/config/system_info/system_info_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/system_info/system_info_config.proto`
Tiny config for the system-info source, currently exposing only `irq_names`. Comments say the data source is mostly one-off and historically had no options, so this field is an additive extension. Risk is limited; the important study note is that behavior is mostly implicit and driven by producer defaults.
