# Research: sources/sysprof/examples/app.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/examples/app.c`
- Purpose: example producer showing how an app can write tracing marks into a Sysprof capture via `SYSPROF_TRACE_FD`.
- Key symbols/config: `sysprof_capture_writer_new_from_env(0)`, `SYSPROF_CAPTURE_CURRENT_TIME`, repeated `sysprof_capture_writer_add_mark()` calls, `SIGPIPE` ignored for robustness, optional `sched_getcpu()` on Linux.
- Dependencies/integration: links against GLib and `libsysprof-capture`; demonstrates the public capture-writer API and expected environment contract from Sysprof.
- Risks/study notes: example intentionally exits if the env var is absent; useful study point for mark fields and time units (`nsec` for timestamps/duration).
