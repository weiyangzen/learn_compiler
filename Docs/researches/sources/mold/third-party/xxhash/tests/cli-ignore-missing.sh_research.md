# Research: sources/mold/third-party/xxhash/tests/cli-ignore-missing.sh

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/cli-ignore-missing.sh`
Purpose: shell regression test for `--ignore-missing` verification semantics. Important behavior: covers normal success, failure on missing file without flag, success when at least one file is verified under `--ignore-missing`, and failure when all listed files are missing. Dependencies/integration: directly matches `XSUM_checkFile()` result logic around `nMatchedChecksums` and `ignoreMissing`. Risks/study notes: cleanup is best-effort with `|| true`; behavior is exit-code-focused.
