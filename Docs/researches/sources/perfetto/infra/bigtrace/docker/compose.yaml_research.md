# Research: sources/perfetto/infra/bigtrace/docker/compose.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/bigtrace/docker/compose.yaml`
Purpose: local container-compose topology for Bigtrace.

- Defines `worker` with replicated deployment count `3`, built from `./worker/Dockerfile`.
- Defines `orchestrator` built from `./orchestrator/Dockerfile`, published on `5051`, depending on `worker`.
- Integration role: local/dev orchestration parallel to the Kubernetes manifests.
- Risk/study note: only build and port wiring are shown; worker service exposure and network details are implicit defaults.
