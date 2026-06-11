# Research: sources/lttng-tools/extras/core-handler/install.sh

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/core-handler/install.sh`
Installer script that backs up `/proc/sys/kernel/core_pattern` to `core_pattern.bkp` and replaces it with a pipe to `handler.sh` plus kernel `%` specifiers. It integrates the sample handler with Linux coredump routing. Risks are privileged global system mutation, no rollback automation, and reliance on `readlink -e`/current script location.
