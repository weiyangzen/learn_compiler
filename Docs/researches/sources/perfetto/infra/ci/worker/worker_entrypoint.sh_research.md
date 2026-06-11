# Research: sources/perfetto/infra/ci/worker/worker_entrypoint.sh

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/worker/worker_entrypoint.sh`
Purpose: entrypoint for the privileged outer worker container running on each CI VM.

- Reads `num-workers` and `sandbox-img` from instance metadata.
- Pulls the latest sandbox image.
- Recreates a dedicated Docker bridge network `sandbox` and inserts an iptables `DOCKER-USER` reject rule blocking metadata-server access to `169.254.0.0/16`.
- Generates a `supervisord.conf` that starts `NUM_WORKERS` copies of `sandbox_runner.py`, each with a distinct `SANDBOX_ID`, and autorestarts them.
- Integration role: process supervisor and network-policy setup for parallel sandbox runners on a single VM.
- Risks/study notes: metadata blocking is network-based and specific to the `sandbox` bridge; failure to maintain that network/iptables state would weaken service-account isolation.
