# Research: sources/perfetto/src/base/test/tmp_dir_tree.h

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/tmp_dir_tree.h`
Declares `TmpDirTree`’s API: `path`, `AbsolutePath`, `AddDir`, `AddFile`, and `TrackFile`. It is pure test support with move/copy disabled and destructor-driven cleanup. Study point: comments make parent-directory creation the caller’s responsibility; there is no recursive mkdir behavior here.
