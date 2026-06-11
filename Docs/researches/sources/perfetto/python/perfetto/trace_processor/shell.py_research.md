# Research: sources/perfetto/python/perfetto/trace_processor/shell.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_processor/shell.py`
Purpose: subprocess launcher for `trace_processor_shell` in HTTP daemon mode.

Important symbols/configuration: `TP_PORT = 9001` is the fixed port when `unique_port=False`. `load_shell()` computes bind address, resolves executable path, handles Windows `.exe` vs Python-script launch, appends flags like `--no-ftrace-raw`, `--dev`, `--add-sql-package`, and polls `/status` until startup succeeds or times out.

Dependencies/integration: depends on `PlatformDelegate`, `PerfettoException`, `urllib.request` for readiness probing, and `SqlPackage` typing via `TYPE_CHECKING`. Called by `TraceProcessor._create_tp_http`.

Risks/study notes: readiness loop sleeps in one-second increments and treats startup as failed quickly by default. Stderr is discarded when `verbose=True`, so failure diagnostics differ by mode.
