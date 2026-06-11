# Research: sources/perfetto/protos/perfetto/config/inode_file/BUILD.gn

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/inode_file/BUILD.gn`
GN proto-library target for the deprecated inode-file config. It compiles only `inode_file_config.proto`. Integration role is simply keeping the proto in the generated build graph. Risk is mostly maintenance drift, matching the proto’s own deprecation warning.
