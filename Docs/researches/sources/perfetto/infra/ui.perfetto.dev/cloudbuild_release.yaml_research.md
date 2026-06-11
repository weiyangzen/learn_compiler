# Research: sources/perfetto/infra/ui.perfetto.dev/cloudbuild_release.yaml

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/ui.perfetto.dev/cloudbuild_release.yaml`
- Purpose: Cloud Build config for `canary`, `stable`, and release-branch UI publishing.
- Important configuration: passes `$BRANCH_NAME` into the same builder entrypoint; same timeout and machine type as autopush.
- Integration role: branch-to-channel promotion/release pipeline.
- Risks: channel mapping is delegated to shell logic, so trigger branch naming must stay aligned with script expectations.
