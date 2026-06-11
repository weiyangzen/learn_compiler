# Research: sources/perfetto/src/traced/probes/filesystem/BUILD.gn

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/BUILD.gn`
Packages the inode/filesystem probe implementation as `filesystem`, with protozero trace/config deps and tracing-core integration; unit tests cover scanner, mount parsing, cache, prefix, and range logic. Source composition shows this area is self-contained around `inode_file_data_source` plus several helper structures. Integration note: it depends on `..:data_source`, making it part of traced probe plumbing rather than a standalone library.
