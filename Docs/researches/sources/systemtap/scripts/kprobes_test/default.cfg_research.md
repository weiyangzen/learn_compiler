# Research: sources/systemtap/scripts/kprobes_test/default.cfg

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/default.cfg`
- Purpose: default workload configuration for kprobes testing.
- Important symbols/configuration: `config_opts['load_cmds']` lists long-running LTP command arrays to exercise syscalls, IPC, DIO, FS, MM, TCP, and LVM.
- Dependencies: assumes `/usr/local/ltp/runltp` and those test groups exist.
- Integration role: consumed by `run_module.py` to generate system activity while probes are loaded.
- Risks/study notes: workload is intentionally heavy and can destabilize systems already under probe stress.
