# Research: sources/perfetto/gn/write_buildflag_header.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/write_buildflag_header.py`
- Generates `perfetto_build_flags.h` from an `--rsp` response file containing `--flags key=value ...`. It normalizes `true/false` to `1/0`, emits `PERFETTO_BUILDFLAG_DEFINE_*` macros, and builds a `kPerfettoBuildFlags` array containing only boolean flags.
- Integration is the source of generated build-flag headers used by C/C++. Risks: non-boolean flags are defined but excluded from the runtime array, `_escape_value` is currently unused, and header guard naming is based on output path text.
