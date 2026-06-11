# Research: sources/systemtap/scripts/kprobes_test/run_module.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/run_module.py`
- Purpose: inserts the generated kprobe module, runs configured load generators, removes the module, and harvests syslog output into `probe.out`.
- Important symbols/configuration: tails `/var/log/messages` from current size, handles log rotation, waits for `kprobe_module unloaded`, and optionally runs `load_cmds` with redirected output.
- Dependencies: Python 2, `/sbin/insmod`, `/sbin/rmmod`, `/var/log/messages`, `select`, and config options.
- Integration role: execution-and-capture step used by `kprobes_test.py`.
- Risks/study notes: tightly bound to classic syslog file logging rather than journald APIs; insmod failure is treated as semi-acceptable because all probes may be unregistrable.
