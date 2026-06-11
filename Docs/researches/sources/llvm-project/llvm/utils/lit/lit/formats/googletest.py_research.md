# Research: sources/llvm-project/llvm/utils/lit/lit/formats/googletest.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/formats/googletest.py`
GoogleTest adapter that discovers tests via `--gtest_list_tests`, optionally shards them, executes shards with JSON output, and can post-process shard JSON into per-test results. Key logic lives in `get_num_tests`, `getTestsInDirectory`, `execute`, `prepareCmd`, and `post_process_shard_results`; it depends on `lit.util.executeCommand`, `lit.Test`, `json`, and env vars like `GTEST_OUTPUT`. Risks: mutable `test.config.environment`, JSON-file lifecycle, shard naming/path parsing, and handling of crash/no-JSON cases.
