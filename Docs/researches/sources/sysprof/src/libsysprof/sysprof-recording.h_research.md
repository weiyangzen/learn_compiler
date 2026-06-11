# Research: sources/sysprof/src/libsysprof/sysprof-recording.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-recording.h`
Purpose: public control/inspection API for active recordings. Important symbols: `SysprofRecordingPhase` enum, diagnostics listing, duration/event-count getters, subprocess getter, async `wait_*()` and `stop_*()`, reader creation, and fd duplication. Dependencies: GIO async types and capture reader API. Integration: consumer-facing handle returned by `SysprofProfiler`. Study note: phase enum is reused by phase-selective instruments such as subprocess-output.
