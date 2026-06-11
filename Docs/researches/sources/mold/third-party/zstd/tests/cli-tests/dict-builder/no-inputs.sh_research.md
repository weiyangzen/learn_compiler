# Research: sources/mold/third-party/zstd/tests/cli-tests/dict-builder/no-inputs.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/dict-builder/no-inputs.sh`
Purpose: tests training mode with no inputs. Key case: `zstd --train`. Dependencies: shell. Integration: covers CLI validation for missing training files. Risks/study notes: script has no `set -e` or explicit expected-failure check, so harness behavior matters.
