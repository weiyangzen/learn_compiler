# Research: sources/perfetto/include/perfetto/ext/base/thread_utils.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/thread_utils.h`
Purpose: thread naming helpers with platform-specific implementations. Important symbols: `MaybeSetThreadName` and `GetThreadName`. Dependencies/integration: uses `pthread_*name*` on POSIX-family systems, `prctl` on Android, and exported implementations on Windows. Risks/study: thread names are truncated to 15 characters on supported POSIX systems due to platform limits.
