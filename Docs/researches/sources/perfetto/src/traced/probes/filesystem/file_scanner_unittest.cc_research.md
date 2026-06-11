# Research: sources/perfetto/src/traced/probes/filesystem/file_scanner_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/file_scanner_unittest.cc`
Exercises synchronous/asynchronous scan completion, early-stop behavior, and discovered entry sets against filesystem testdata. The `TestDelegate` adapter makes termination and collection behavior explicit, while `StatFileEntry` ensures expected `st_dev`/`st_ino` values come from the live filesystem rather than hardcoded constants. Risk gap: tests only cover directories and regular files, not symlink rejection, unknown `d_type`, permission failures, or multi-root ordering.
