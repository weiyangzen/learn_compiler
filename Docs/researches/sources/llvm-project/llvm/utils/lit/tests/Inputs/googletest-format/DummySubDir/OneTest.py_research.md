# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format/DummySubDir/OneTest.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format/DummySubDir/OneTest.py`
Purpose: dummy GoogleTest-compatible executable for `lit.formats.GoogleTest`, with two modes: discovery via `--gtest_list_tests` and shard execution via `GTEST_*` environment variables. Key symbols/config are the hard-coded test list, JSON `output`/`dummy_output`, and shard gate on `GTEST_SHARD_INDEX == "0"`; shard 0 emits stdout/stderr plus a failing test and an `UNRESOLVED` result in JSON, other shards emit an empty suite. Depends only on `os`/`sys`; integration role is validating lit’s gtest discovery, sharding, JSON ingestion, stderr capture, skipped/unresolved/failure mapping, and nonzero shard exit handling. Risk/study note: behavior is intentionally brittle with strict argv/env validation, and the JSON is hand-written rather than produced by real gtest.
