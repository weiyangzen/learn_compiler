# Research: sources/sysprof/src/sysprof/main.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/main.c`
- Purpose: GUI entry point for the `sysprof` application.
- Important symbols/config: initializes sysprof clock, ignores `SIGPIPE`, sets gettext locale, initializes `libdex`, eagerly creates the default dex thread-pool scheduler, then runs `SysprofApplication`.
- Dependencies: GTK, libdex, `sysprof-capture.h`, local `sysprof-application.h`.
- Integration role: top-level process bootstrap for the desktop application.
- Risks: minimal here; most behavior is delegated to `SysprofApplication`.
- Study notes: explicit scheduler setup suggests background async work is expected immediately in the GUI.
