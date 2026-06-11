# Research: sources/perfetto/infra/ci/sandbox/sandbox_entrypoint.sh

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/sandbox/sandbox_entrypoint.sh`
Purpose: container entrypoint for one ephemeral GitHub Actions runner sandbox.

- Copies `github-action-runner` into `/tmp`, configures it with `./config.sh --unattended --ephemeral --replace`, and reads the registration token from `GITHUB_TOKEN_PATH`.
- Points gcloud at a delegated token file via `auth/access_token_file` and enables parallel composite uploads.
- Installs a `SIGTERM` trap that stops the running job process and deregisters the runner with `./config.sh remove`.
- Runs the GitHub runner with `GITHUB_TOKEN="" ./run.sh`.
- Integration role: innermost sandbox job executor launched by `sandbox_runner.py`.
- Risks/study notes: cleanup depends on receiving `SIGTERM`; the script assumes bundled runner files and gcloud are already in the image.
