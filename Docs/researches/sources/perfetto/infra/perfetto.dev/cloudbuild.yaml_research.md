# Research: sources/perfetto/infra/perfetto.dev/cloudbuild.yaml

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/cloudbuild.yaml`
- Purpose: Cloud Build trigger config for the docs site.
- Important configuration: one step uses container `europe-docker.pkg.dev/perfetto-ui/builder/perfetto-ui-builder` and runs `infra/perfetto.dev/cloud_build_entrypoint.sh`; timeout is `900s`.
- Integration role: binds repo changes to the shared builder image used by Perfetto infrastructure.
- Risks: config must be manually mirrored into Cloud Console trigger YAML per comment, so repo and trigger can drift.
