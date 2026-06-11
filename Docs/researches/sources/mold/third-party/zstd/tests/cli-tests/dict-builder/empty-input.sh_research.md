# Research: sources/mold/third-party/zstd/tests/cli-tests/dict-builder/empty-input.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/dict-builder/empty-input.sh`
Purpose: checks dictionary training with one empty input among many generated samples. Key cases: generate 50 files plus `empty`, then `zstd -q --train empty file*`. Dependencies: `datagen`, shell. Integration: negative/edge coverage for dictionary trainer input handling. Risks/study notes: no explicit assertion beyond command success.
