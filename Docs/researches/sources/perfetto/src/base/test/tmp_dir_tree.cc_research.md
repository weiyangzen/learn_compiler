# Research: sources/perfetto/src/base/test/tmp_dir_tree.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/tmp_dir_tree.cc`
Implements `TmpDirTree`, a small RAII helper for assembling directory/file hierarchies under a temporary root and cleaning them in LIFO order. Dependencies are `TempDir`, file utils, and `ScopedFile`; integration role is test-fixture support for filesystem-heavy tests. Risk/study point: cleanup assumes files are removed before directories via the two stacks, so callers must register nested paths coherently.
