# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/golden.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/golden.sh`
Purpose: regression test against the checked-in golden compression corpus. Key cases: recursive mirror-output compression, test mode verification, target compressed block size, and a noted PR `#3517` regression scenario with `--zstd=mml=7`. Dependencies: `ZSTD_REPO_DIR`, shell, golden corpus. Integration: higher-value corpus-based compression regression coverage. Risks/study notes: depends on external golden data tree and recursive output-dir logic.
