# Research: sources/perfetto/src/traced/probes/packages_list/packages_list_parser.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/packages_list/packages_list_parser.cc`
Purpose: parses one line of Android `packages.list` into a `Package` struct. It tokenizes by spaces and decodes selected positional fields: name, uid, debuggable, profileable-from-shell, version code, profileable, and installed-by.

Important symbols/configuration: parsing uses `strtoll` with end-pointer validation and logs per-field parse failures. Risks/study notes: the parser is positional and ignores missing trailing fields, so compatibility depends on file format stability; it mutates only the known indices and otherwise returns `true` even if some later optional fields are absent.
