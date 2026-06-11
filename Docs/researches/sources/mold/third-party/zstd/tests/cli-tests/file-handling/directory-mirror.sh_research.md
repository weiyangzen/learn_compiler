# Research: sources/mold/third-party/zstd/tests/cli-tests/file-handling/directory-mirror.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-handling/directory-mirror.sh`
Purpose: tests mirrored output-directory behavior across relative, in-directory, absolute, and dot-containing paths. Key cases: recursive compress/decompress using `--output-dir-mirror` and recursive `diff`. Dependencies: shell, `diff`, `zstd`. Integration: directly exercises `UTIL_createMirroredDestDirName()` and related path-trimming logic. Risks/study notes: strong coverage for path normalization; especially relevant because `util.c` contains bespoke trimming and `..` rejection logic.
