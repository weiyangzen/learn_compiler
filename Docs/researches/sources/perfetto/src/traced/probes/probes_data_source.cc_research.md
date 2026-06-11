# Research: sources/perfetto/src/traced/probes/probes_data_source.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/probes_data_source.cc`
Minimal implementation file for `ProbesDataSource`, only wiring constructor fields and default destructor. Its purpose is ABI ownership of the base class and out-of-line vtable anchor. Integration role is foundational but trivial; study note: all meaningful behavior lives in subclasses and the header.
