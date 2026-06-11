# Research: sources/perfetto/protos/perfetto/metrics/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/BUILD.gn`
Builds the top-level metrics proto set with `zero` generation, descriptor emission (`metrics.descriptor`), and visibility scoped to trace-processor metric descriptor generation. It also builds `custom_options.proto` separately with protobuf import dirs. This file is important for understanding how metric schemas become trace-processor descriptors, not just ordinary generated structs.
