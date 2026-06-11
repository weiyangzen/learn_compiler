# Research: sources/perfetto/protos/perfetto/config/sys_stats/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/sys_stats/BUILD.gn`
Build rule for `sys_stats_config.proto`, depending on `../../common:@TYPE@` because the config imports common counter enums. This is standard Perfetto proto packaging for the Linux `/proc` poller data source. No logic beyond target declaration.
