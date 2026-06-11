# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-dir-without-write-perm.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-file-to-dir-without-write-perm.sh`
Purpose: regression test for file-stat tracing while writing into a directory with no permissions, referencing issue `#3523`. Key cases: compress with `--trace-file-stat -o out/file.zst`, then verify archive. Dependencies: `datagen`, shell. Integration: targets metadata/stat code paths under awkward filesystem permissions. Risks/study notes: no `set -e`; behavior depends on environment allowing the specific chmod scenario.
