# Research: sources/perfetto/src/traced/probes/journald/BUILD.gn

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/journald/BUILD.gn`
Purpose: GN build definition for the Linux journald probe added in 2026. It links probe infrastructure, Linux config/trace protos, and `dl` because the implementation loads `libsystemd` dynamically.

Important symbols/configuration: separates runtime source set from test-only unit-test set; no direct systemd header dependency is encoded here because the implementation avoids compile-time linkage. Integration role: makes `linux.systemd_journald` an optional traced probe on supported Linux builds.
