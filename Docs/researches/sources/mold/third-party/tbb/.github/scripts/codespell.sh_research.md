# Research: sources/mold/third-party/tbb/.github/scripts/codespell.sh

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/tbb/.github/scripts/codespell.sh`
Purpose: CI helper script that runs `codespell` and filters out many known false positives before deciding failure.

Important symbols/configuration: skips `.github`; `IGNORE_COMMAND` is a large `sed` deletion pipeline keyed to file-specific/token-specific exemptions; exits `1` if any post-filter output remains.

Dependencies/integration: invoked from GitHub Actions CI.

Risks/study notes: heavy inline filtering is brittle and hard to maintain; backtick command substitution and unquoted expansions make the script functional but shell-style dated.
