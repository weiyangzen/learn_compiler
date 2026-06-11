# Research: sources/lttng-tools/tests/regression/tools/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/Makefile.am`
- Main build/distribution manifest for regression helper programs, shared-object shims, and large numbers of scripts in `tests/regression/tools`.
- Important configuration includes `FORCE_SHARED_LIB_OPTIONS` for LD_PRELOAD-style helper libraries, `LIB_COMMON_GPL`, `LIB_LTTNG_CTL`, `LIBTAP`, conditional `NO_SHARED` branches, and the large `noinst_PROGRAMS`/`noinst_SCRIPTS` inventories.
- Integration role is broad: it supplies compiled helpers for health, live, notification, rotation, and trigger tests while also copying all scripts/config fixtures into out-of-tree build directories.
- Risk/study note: this file is highly manual and cross-cuts many subsystems, so missing one filename or build flag can silently break specific tests without obvious locality.
