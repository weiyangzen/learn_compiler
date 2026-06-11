# Research: sources/perfetto/infra/git_mirror_bot/Makefile

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/git_mirror_bot/Makefile`
Purpose: operational shortcuts for the Git mirror bot VM.

- Defines project, VM name, and zone.
- Targets:
  - `ssh` into the VM as `gitbot`,
  - `stop` to delete the instance,
  - `start` to create the instance with metadata-provided startup script and main Python program.
- Integration role: manual lifecycle control for the dedicated mirror bot machine.
- Study note: startup injects both `startup-script.sh` and `mirror_aosp_to_ghub_repo.py` via instance metadata.
