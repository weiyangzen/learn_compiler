# Research: sources/perfetto/infra/ui.perfetto.dev/cloudbuild.yaml

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/ui.perfetto.dev/cloudbuild.yaml`
- Purpose: Cloud Build config for the `autopush` UI channel from `main`.
- Important configuration: runs builder image `/ui_builder_entrypoint.sh autopush`, timeout `3600s`, machine type `E2_HIGHCPU_32`.
- Integration role: mainline UI publishing pipeline.
- Risks: hard-coded performance assumptions in comment can drift as build size changes.
