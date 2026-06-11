# Research: sources/mold/third-party/zstd/tests/cli-tests/decompression/detectErrors.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/decompression/detectErrors.sh`
Purpose: ensures known-bad compressed files fail integrity testing. Key cases: iterate over `golden-decompression-errors` corpus and require `zstd -t` failure. Dependencies: `ZSTD_REPO_DIR`, shell `die`. Integration: negative decompression/regression coverage. Risks/study notes: simple and strong as long as corpus stays curated.
