# Research: sources/mold/third-party/zstd/tests/cli-tests/dictionaries/dictionary-mismatch.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/dictionaries/dictionary-mismatch.sh`
Purpose: validates that decompression requires the correct dictionary. Key cases: compress with `dicts/0`, succeed with matching dict, fail with wrong/no dict. Dependencies: `platform.sh`, shell, prebuilt `files/` and `dicts/` fixtures. Integration: important dictionary-ID/mismatch regression coverage. Risks/study notes: large data-generation block is disabled with `if [ false ]`, so this test relies entirely on prechecked fixtures.
