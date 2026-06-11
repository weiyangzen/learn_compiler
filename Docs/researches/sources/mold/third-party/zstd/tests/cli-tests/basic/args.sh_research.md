# Research: sources/mold/third-party/zstd/tests/cli-tests/basic/args.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/basic/args.sh`
Purpose: negative CLI parsing smoke tests for bad options/arguments. Key cases: unknown long/short flags, malformed `--adapt`, malformed `--train-cover`. Dependencies: shell test harness functions like `println` and a `zstd` binary in PATH. Integration: verifies parser rejects invalid input. Risks/study notes: no `set -e` and no explicit `die` checks, so the script mainly relies on commands failing and later harness behavior.
