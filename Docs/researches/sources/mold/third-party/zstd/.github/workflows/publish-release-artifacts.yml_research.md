# Research: sources/mold/third-party/zstd/.github/workflows/publish-release-artifacts.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/publish-release-artifacts.yml`
- **Purpose / configuration:** Release workflow that archives the tagged source tree, derives `VERSION` from tag names like `v1.2.3`, emits `.tar.zst` and `.tar.gz`, creates SHA-256 sums, optionally signs artifacts with a GPG key from secrets, and publishes via `skx/github-action-publish-binaries`.
- **Integration / risks / notes:** This is the release-packaging pipeline, so it is directly relevant to distributed source artifacts and reproducibility. It depends on tag naming convention, `git archive`, installed `zstd`/`gzip`/`gpg`, and secrets presence. Risk: checkout action comment says `tag=v3` while pinned commit may not obviously reflect that; signing is optional, so unsigned releases are possible if secrets are absent.
