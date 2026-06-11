# Research: sources/systemtap/stap-exporter/stap-exporter.in

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/stap-exporter/stap-exporter.in`
- Purpose: Python 3 HTTP exporter that discovers `.stp` scripts in a configured directory, starts/stops them on demand or automatically, and serves each script’s `__prometheus` procfs output over HTTP.
- Important symbols: `Session` models one script and subprocess lifecycle; `SessionMgr` scans available scripts once at startup; `HTTPHandler.do_GET()` maps `/<scriptname>` to `Session.collect_output()`; globals `proc_path_lkm` and `proc_path_bpf` define LKM vs BPF procfs search roots.
- Dependencies/config: generated `script_dir` from `%sysconfdir%`; expects scripts runnable as executables, `stap`’s `-m` module naming to create procfs subdirs, and procfs metrics file `__prometheus`; uses stdlib `http.server`.
- Integration role: lightweight bridge from SystemTap-generated procfs metrics to Prometheus scraping; supports concurrent exporter instances via pid-derived `proc_basename`.
- Risks/study notes: no auth/TLS/rate limiting; script names containing `"autostart"` trigger automatic restart policy by name convention alone; `send_msg` uses mutable default `{}` arg though harmless here; exception handling is broad and hides failure types; `keepalive` controls delayed teardown but only for non-autostart sessions.
