# Research: sources/systemtap/scripts/kprobes_test/stap_run_module.py

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/scripts/kprobes_test/stap_run_module.py`
- Purpose: Python 2 helper that launches `staprun` on `probe_module.ko`, optionally runs workload commands, then captures `data.log` until the module unload marker appears.
- Important symbols: `run_module()` is the only real API; it uses `os.spawnvp` for `staprun` and optional `load_cmds`, sends `SIGINT` to stop the module, and copies incremental log output into `config_opts['probes_result']`.
- Dependencies/config: expects `staprun` in `PATH`, `probe_module.ko` in CWD, `config_opts['load_cmds']` as argv lists, and a module that logs `probe_module unloaded`.
- Integration role: execution backend for `stap_probes_test.py`; it hides module lifecycle and produces the result file later parsed into per-probe status.
- Risks/study notes: `select.error` handler references `EINTR` without importing it; log tailing logic repeatedly reopens the file and uses `start_pos/end_pos` offsets manually; fixed retry/timeout behavior may miss slow flushes; cleanup is minimal and assumes single-writer local files.
