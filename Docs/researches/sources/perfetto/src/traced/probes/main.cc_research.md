# Research: sources/perfetto/src/traced/probes/main.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/main.cc`
Purpose: trivial traced-probes entry point. It delegates `main(argc, argv)` directly to `perfetto::ProbesMain`.

Integration role: keeps executable startup logic centralized in the traced library rather than the binary wrapper. Study note: there is no argument preprocessing here.
