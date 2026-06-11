# Research: sources/perfetto/gn/perfetto_python.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_python.gni`
Metadata/stub templates for Python libraries and binaries used by build generators, writing touched output files and attaching `perfetto_data` plus `perfetto_python_main` metadata. There is no real Python packaging logic in GN itself. Integration role is representing Python assets to downstream generators; risk is low but generator metadata fidelity is critical.
