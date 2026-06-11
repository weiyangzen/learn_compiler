# Research: sources/mold/third-party/tbb/.github/workflows/ossf-scorecard.yml

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/.github/workflows/ossf-scorecard.yml`
Runs OSSF Scorecard on branch protection events, daily schedule, and `master` pushes. It checks out with `persist-credentials: false`, runs `ossf/scorecard-action` to produce `results.sarif`, and enables `publish_results: true`; artifact and SARIF upload steps are present but commented out. Integration role is supply-chain posture tracking; risk is that GitHub code-scanning upload is currently disabled despite `security-events: write`.
