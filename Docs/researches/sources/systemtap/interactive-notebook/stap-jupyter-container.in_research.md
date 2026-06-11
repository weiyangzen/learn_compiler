# Research: sources/systemtap/interactive-notebook/stap-jupyter-container.in

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/stap-jupyter-container.in`
Purpose: launcher/build/publish/remove wrapper for an `isystemtap` podman container. Important configuration is mode parsing (`--run`, `--pull`, `--build`, `--publish`, `--remove`), image repo/tag/key options, host SSH key staging for container-to-host `ssh 127.0.0.1`, runtime env extraction from generated `constants.py`, and conditional UID/GID mappings for rootless runs; dependencies are `podman`, `ssh`, `awk`, `grep`, `mktemp`, and installed notebook assets. Integration role: it provides the containerized notebook workflow while still executing host `stap`. Risks/study notes: it touches `authorized_keys`, mounts host `/proc`, uses `--privileged --net=host`, and has some variable inconsistencies (`podman login $REPO` vs parsed repo option), so security/robustness deserves scrutiny.
