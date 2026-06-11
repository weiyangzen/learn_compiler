# Research: sources/perfetto/gn/perfetto_host_executable.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_host_executable.gni`
Template for host-only tools that need a convenient location even in cross-compiling or Android builds: it builds the target on `host_toolchain` and either copies it to `root_out_dir` or exposes a dependency-only group in embedder/generator modes. Important details are host suffix handling and the copy-vs-group split. Integration role is developer ergonomics and script compatibility; risk is subtle path behavior differences across standalone vs embedder environments.
