# Research: sources/sysprof/src/libsysprof/sysprof-spawnable.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-spawnable.h`
Purpose: public API for configuring a spawnable subprocess target. Important symbols: argv/env/cwd setters/getters, fd mapping APIs, trace-fd and `LD_PRELOAD` helpers, spawn entry point, and subprocess flags accessors. Dependencies: GIO subprocess APIs and `sysprof-capture.h`. Integration: caller-facing way to tell the profiler what to run and how to wire it. Study note: fd iteration is callback-based, reflecting the internal mapping table.
