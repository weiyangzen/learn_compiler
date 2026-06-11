# Research: sources/perfetto/tools/setup_minikube_cluster.sh

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/setup_minikube_cluster.sh`
- Purpose: brings up a local Minikube-based Bigtrace deployment by building Docker images and applying Kubernetes manifests.
- Important symbols/config: operates from `infra/bigtrace/docker`; toggles Docker environment with `eval $(minikube docker-env)` and undo form `-u`; applies worker/orchestrator deployment and service YAMLs.
- Dependencies/integration: requires `minikube`, Docker, and the Bigtrace Docker context under `infra/bigtrace/docker`.
- Risks/study notes: no parameterization, health checks, or idempotence guards beyond whatever Kubernetes provides; `eval`-based environment mutation is shell-session sensitive.
