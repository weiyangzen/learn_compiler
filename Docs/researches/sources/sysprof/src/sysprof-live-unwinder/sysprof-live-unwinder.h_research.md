# Research: sources/sysprof/src/sysprof-live-unwinder/sysprof-live-unwinder.h

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-unwinder.h`
- Purpose: public local header for the `SysprofLiveUnwinder` GObject API.
- Important API: creation with capture writer and optional `kallsyms` FD, plus event ingestion methods for process discovery, exits, forks, mmaps, and sampled stacks.
- Dependencies: `sysprof.h`, GObject type macros.
- Integration role: stable façade consumed by `main.c` perf translator.
- Risks: caller must pass coherent event ordering and capture timestamps; object does not hide that complexity.
- Study notes: header is intentionally event-oriented rather than exposing lower-level unwind details.
