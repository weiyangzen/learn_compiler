# Research: sources/systemtap/staplog.c

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/staplog.c`
- Crash utility extension for recovering SystemTap relay-buffer output from kernel memory or dumps.
- Registers `staplog` and hidden cleanup command `staplog_cleanup` with crash’s extension API.
- Reads `struct rchan` and per-CPU `rchan_buf` state via crash `readmem()` and `MEMBER_OFFSET()` introspection; compatibility path supports an older transport format via `old_format`.
- `setup_global_data()` resolves `_stp_relay_data` in a trace module, discovers whether buffers are global or per-CPU, and caches enough metadata to dump log subbuffers.
- `output_cpu_logs()` iterates ring-buffer subbuffers, strips padding, writes recovered bytes to `cpuN` or `global` files, and optionally dumps a `.may_broken` tail region with `-a`.
- Integration role: binary-tooling support for postmortem/runtime buffer extraction, not part of the Dyninst path.
- Risks/study notes: behavior depends heavily on debug info and assumed structure layouts; comments explicitly note the STP transport v1 path is effectively obsolete but retained for compatibility.
