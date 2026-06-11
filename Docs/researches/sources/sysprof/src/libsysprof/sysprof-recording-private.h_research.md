# Research: sources/sysprof/src/libsysprof/sysprof-recording-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-recording-private.h`
Purpose: private recording state and internal orchestration helpers. Important symbols/config: `_SysprofRecording` fields for timing/statistics, diagnostics store, spawnable, writer, instruments, control fiber/channel, subprocess, and `use_sysprofd`; internal helpers for lifecycle, file attachment, diagnostics, and process-following. Dependencies: libdex, instrument/diagnostic/spawnable internals, capture writer types. Integration: central hub every instrument interacts with during prepare/record/augment phases. Study note: comments explicitly state instruments should write through the main-thread writer path unless they proxy state back.
