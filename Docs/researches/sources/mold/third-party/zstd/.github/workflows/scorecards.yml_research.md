# Research: sources/mold/third-party/zstd/.github/workflows/scorecards.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/scorecards.yml`
- **Purpose / configuration:** Runs OSSF Scorecards on `dev`, on schedule, and on branch protection changes. Uploads SARIF results as both artifact and GitHub code-scanning data.
- **Integration / risks / notes:** Pure supply-chain/security metadata workflow; no effect on core zstd binaries, but relevant to repository hygiene and provenance. Limited to `facebook/zstd` via `if:` guard.
