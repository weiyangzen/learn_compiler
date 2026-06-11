# Research: sources/mold/third-party/xxhash/.github/workflows/scorecard.yml

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/xxhash/.github/workflows/scorecard.yml`
- Purpose: scheduled OpenSSF Scorecard supply-chain analysis with SARIF upload.
- Important symbols/config: triggers on branch protection changes, weekly cron, and pushes to `dev`; `permissions: read-all` by default with per-job escalation for `security-events` and `id-token`; pinned action SHAs.
- Dependencies/integration: integrates with GitHub code scanning and artifact upload; `publish_results: true` enables public Scorecard result publication.
- Risks: mostly operational, not code-level. Push trigger is only for `dev`, so other branches do not refresh results directly.
- Study notes: good example of a security-audit workflow using minimal write permissions.
