# Research: sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints_unittest.cc`
Purpose: validates vendor category discovery from both HAL and file inputs, including malformed-file diagnostics and accessibility filtering. The tests treat the vendor file grammar as part of the contract.

Important coverage: catches missing category headers, missing slashes, empty groups, extra slashes, empty names, whitespace variants, and tracefs writability filtering. Study note: these tests are the best place to learn the expected vendor file format.
