# Research: sources/systemtap/scripts/kprobes_test/stap_probes_test.py

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/scripts/kprobes_test/stap_probes_test.py`
- Purpose: root-only Python 2 harness that repeatedly generates a SystemTap module, runs it, parses probe-hit results, and classifies candidate kprobes into `passed`, `failed`, `untriggered`, and `unregistered`.
- Important symbols: `BucketSet` persists search state; `register_script()` self-installs into `config_opts['rclocal']`; `update_buckets()` implements the core bisect/1-by-1 elimination state machine; `parse_module_output()` filters out probes that registered but never fired; `run_tests()` loops `gen_module() -> run_module() -> parse_module_output()`.
- Dependencies/config: hard-coupled to `config_opts`, `stap_gen_code.gen_module`, `stap_run_module.run_module`, filesystem state files (`probes_db`, `probes_all`, `probes_current`, `probes_result`, logs), and reboot persistence via `rc.local`.
- Integration role: coordinator for the `scripts/kprobes_test` workflow; it survives crashes by pickling `probes` state, re-enters on boot, and gradually shrinks failing probe sets to isolate bad individual probes or bad combinations.
- Risks/study notes: constructor uses mutable default list arguments throughout `BucketSet`, so instances would share lists if more than one were created; pickle-based state is trusted/local only; heavy use of abrupt `sys.exit`; self-modifying `rc.local` and crash-oriented design are intrusive; classification logic treats “combination fails but partitions pass” as a special interaction bug path (`case 3d`), worth tracing carefully.
