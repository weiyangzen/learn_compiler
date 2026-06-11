# Research: sources/perfetto/src/traced/probes/filesystem/fs_mount_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/fs_mount_unittest.cc`
Validates both real-host parsing (`/proc` present on Linux/Android) and synthetic parsing from a temp file with malformed lines. Important check is that resulting keys match `stat()`’d `st_dev` values for `/` and `/dev`, not any textual device field from the mount file. Risk gap: escaping, bind mounts, and odd mount formats are not covered.
