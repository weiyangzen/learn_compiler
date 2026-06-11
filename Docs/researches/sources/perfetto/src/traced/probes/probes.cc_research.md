# Research: sources/perfetto/src/traced/probes/probes.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/probes.cc`
Defines `ProbesMain`, the traced-probes process entrypoint. It parses CLI flags (`--background`, `--cleanup-after-crash`, `--reset-ftrace`, `--version`), optionally daemonizes, sets up Android `/dev/kmsg` FD handling, initializes watchdog limits, installs an optional “all data sources registered” notification callback, connects `ProbesProducer`, and runs the task runner. Dependencies are tracing sockets, `Tracefs`, watchdog/task-runner infrastructure, and environment variables like `ANDROID_FILE__dev_kmsg` and `TRACED_PROBES_NOTIFY_FD`; risk/study note: startup/cleanup behavior is heavily environment-dependent and mixes CLI, Android init, and watchdog crash-flush policy.
