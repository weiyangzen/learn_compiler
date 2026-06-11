# Research: sources/systemtap/scripts/kprobes_test/kprobe_module.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/kprobe_module.c`
- Purpose: generated-module host that registers many kprobes, counts hits, and reports per-symbol outcomes on unload.
- Important symbols: `struct kp_data` stores the kprobe plus atomic use count; `handler_pre()` increments count; `kprobe_init()` registers all probes and marks unregistrable ones as `-1`; `kprobe_exit()` unregisters successful probes and prints counts.
- Dependencies: kernel kprobes API and generated `kprobe_defs.h`.
- Integration role: execution engine for native kprobe stress testing.
- Risks/study notes: registration failures are tolerated per-probe; if no probes register, the module logs `-1` for all and returns the last error.
