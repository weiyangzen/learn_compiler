# Research: sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-stdin-to-stdout.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/file-stat/compress-stdin-to-stdout.sh`
Purpose: tests stat tracing for stdin-to-stdout compression. Key cases: redirected stdin, `-cq`, output redirection. Dependencies: `datagen`, shell. Integration: exercises the pure stream path. Risks/study notes: only verifies resulting archive is testable.
