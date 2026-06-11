# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/levels.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/levels.sh`
Purpose: validates compression level ordering, defaults, clamping, overflow rejection, and env-var precedence. Key cases: `--fast`, standard levels, `--max`, `ZSTD_CLEVEL`, and command-line override. Dependencies: `datagen`, shell helpers like `cmp_size`/`die`. Integration: directly exercises numeric parsing and `init_cLevel()`/level-clamp logic. Risks/study notes: strong behavioral coverage; 32-bit path explicitly skips `--max`.
