# Research: sources/lttng-ust/Makefile.am

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-ust/Makefile.am`
Purpose: top-level Automake file for the `lttng-ust` project. It sets `ACLOCAL_AMFLAGS`, enumerates major subdirectories (`include`, `src`, `tools`, `doc`, `tests`, `extras`), and declares distributed docs/licenses.

Integration: anchors the build tree and exposes a `check-loop` convenience target delegating into `tests`. Risk is low; this is straightforward build orchestration.
