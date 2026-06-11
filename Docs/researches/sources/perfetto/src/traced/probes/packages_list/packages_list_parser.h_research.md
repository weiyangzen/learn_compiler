# Research: sources/perfetto/src/traced/probes/packages_list/packages_list_parser.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/packages_list/packages_list_parser.h`
Purpose: declares the `Package` data structure and single-line parser. The struct models package metadata visible in the parser: name, uid, debuggability/profileability flags, version code, and installer.

Integration role: shared by standalone parsing logic and the datasource that emits package metadata packets. Study note: `profileable` is parsed but the datasource currently serializes only `profileable_from_shell`, not `profileable`, in the visible code.
