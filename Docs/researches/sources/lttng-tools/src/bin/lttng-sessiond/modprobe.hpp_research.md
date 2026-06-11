# Research: sources/lttng-tools/src/bin/lttng-sessiond/modprobe.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/modprobe.hpp`
- Purpose: declares kernel module load/unload helpers.
- Important symbols: `modprobe_remove_lttng_all()`, `modprobe_remove_lttng_control()`, `modprobe_remove_lttng_data()`, `modprobe_lttng_control()`, `modprobe_lttng_data()`.
- Dependencies/configuration: implemented by `modprobe.cpp`.
- Integration role: simple public interface for kernel tracer lifecycle code.
- Risks/study notes: no parameters means all behavior is driven by global configuration and internal static module lists.
