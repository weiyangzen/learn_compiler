# Research: sources/perfetto/src/traced/probes/packages_list/BUILD.gn

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/packages_list/BUILD.gn`
Purpose: GN build rules for both the `packages_list_parser` utility library and the `android.packages_list` datasource, plus unit tests. The datasource depends on Android config/trace protos, regex support, and common Android CPU-per-UID polling helpers.

Integration role: separates parsing logic from datasource logic to enable independent reuse and testing. Study note: unit tests cover both layers through a shared test target.
