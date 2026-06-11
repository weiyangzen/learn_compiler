# Research: sources/systemtap/scripts/kprobes_test/kprobes_test.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/kprobes_test.py`
- Purpose: stateful orchestration script that bisects large probe sets to isolate crashing kprobe points across reboots.
- Important symbols/configuration: `BucketSet` stores current buckets and cumulative outcomes; `register_script()` injects itself into `rc.local`; `update_buckets()` implements the bisection/elimination state machine; `parse_module_output()` filters out untriggered/unregistered probes before bucket decisions; `run_tests()` loops through generate/run/parse cycles.
- Dependencies: Python 2, root, filesystem persistence, `run_module.py`, `gen_code.py`, and config paths.
- Integration role: main automation driver for the kprobes regression/stability search workflow.
- Risks/study notes: intentionally survives system crashes by persisting pickled state and auto-restarting from boot; logic is complex, heavily stateful, and can retest buckets multiple times by design.
