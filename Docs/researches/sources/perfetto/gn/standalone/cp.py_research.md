# Research: sources/perfetto/gn/standalone/cp.py

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/standalone/cp.py`
Tiny copy helper for Ninja/GN that replaces existing destination files/directories, copies either trees or files, and updates mtime to work around a Ninja issue. It is infrastructure glue, not product logic. Study note: the explicit `os.utime` after `copy2` is the key behavior difference from a naive copy.
