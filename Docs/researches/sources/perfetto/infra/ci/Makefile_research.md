# Research: sources/perfetto/infra/ci/Makefile

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/Makefile`
Purpose: top-level build/deploy/ops driver for Perfetto CI worker infrastructure.

- Imports generated config via `python3 config.py makefile`.
- Build targets produce worker and sandbox container images; `.deps/*` stamp files cache build completion.
- `push` publishes `${WORKER_IMG}` and `${SANDBOX_IMG}`.
- GCE flow:
  - uploads `worker/gce-startup-script.sh` to GCS using a content hash in the path;
  - recreates a GCE instance template with nested virtualization, COS image, SSDs, metadata-driven startup config;
  - creates/deletes regional managed instance groups and autoscaling policy.
- Includes frontend deployment and ad hoc single-worker test VM targets.
- Integration role: operational glue between Docker images, GCS, GCE instance templates, and managed instance groups.
- Risks/study notes: autoscaler debug recipe appears line-broken in a fragile way; most ops are destructive/recreate-based; instance-template metadata is the main config channel into workers.
