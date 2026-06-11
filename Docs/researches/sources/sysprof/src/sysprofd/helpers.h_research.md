# Research: sources/sysprof/src/sysprofd/helpers.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/helpers.h`
- Purpose: exported helper API for the daemon-side IPC implementations.
- Important symbols/configuration: declarations for process listing, perf-event open, proc/sys access, and process-info retrieval; Linux headers are conditionally included for perf definitions.
- Dependencies/integration: central utility header shared across `ipc-service-impl.c` and possibly other privileged components.
- Risks/study notes: API is Linux-biased even though some functions degrade to `FALSE` on non-Linux builds.
