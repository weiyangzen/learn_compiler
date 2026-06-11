# Research: sources/sysprof/src/libsysprof/sysprof-thread-info.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-thread-info.c`
- Implements a small GObject wrapper for thread metadata: owning `SysprofDocumentProcess`, thread id, and derived “main thread” status.
- Important properties: `process` and `thread-id` are construct-only; `is-main-thread` is computed by comparing the TID to the process frame PID.
- Integration role: document/process inspection API for UI and test tools.
- Risks/study notes: “main thread” is Linux-model specific and derived from PID/TID equality.
