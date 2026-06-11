# Research: sources/perfetto/infra/ci/worker/sandbox_runner.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/worker/sandbox_runner.py`
Purpose: supervisor-managed process that launches one sandbox container hosting one ephemeral GitHub Actions runner.

- Builds a unique container name from host name plus `SANDBOX_ID`.
- On signals, stops the sandbox container and exits.
- `create_sandbox_token` impersonates `SANDBOX_SVC_ACCOUNT` to mint a short-lived access token written atomically to disk.
- `main()`:
  - refreshes `/tmp/perfetto_ci_lastrun`,
  - removes stale containers,
  - constructs `docker run` with isolated `sandbox` network, `SYS_PTRACE`, DNS override, gcplogs, and a per-run `/tmp` bind mount,
  - writes GitHub registration token and delegated service token into that mount,
  - refreshes the delegated token every 50 minutes while the container is alive.
- Integration role: middle layer between the privileged worker container and the inner sandbox runner container.
- Risks/study notes: container isolation still shares the host Docker daemon indirectly through the outer worker; token refresh is file-based and assumes the sandbox rereads/accesses the token file as needed.
