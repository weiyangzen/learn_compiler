# Research: sources/lttng-tools/src/bin/lttng-sessiond/modprobe.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/modprobe.cpp`
- Purpose: loads and unloads LTTng kernel modules, including control modules and probe/data modules, with either libkmod or `/sbin/modprobe` fallback.
- Important symbols: static module lists `kern_modules_control_core[]` and `kern_modules_probes_default[]`; global dynamic probe list state `probes`, `nr_probes`, `probes_capacity`; `modprobe_lttng_control()`, `modprobe_lttng_data()`, and corresponding removal helpers; `append_list_to_probes()` parses comma-separated user-configured probe lists and prefixes `lttng-probe-`.
- Dependencies/configuration: consumes `the_config.kmod_probes_list` and `kmod_extra_probes_list`; conditional `HAVE_KMOD` path uses libkmod for structured load/remove and dependency-aware recursive unload, otherwise shells out to `/sbin/modprobe`.
- Integration role: called by kernel tracer init/cleanup in `kernel.cpp` and final module teardown in `main.cpp`.
- Risks/study notes: global mutable probe list state must be freed/reset carefully; optional vs required module policy changes failure behavior significantly. Fallback `system()` path is less structured and depends on command availability and shell exit status.
