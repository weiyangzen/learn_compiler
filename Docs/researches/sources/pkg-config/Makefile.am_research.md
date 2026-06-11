# Research: sources/pkg-config/Makefile.am

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/Makefile.am`
Purpose: top-level automake file for building/installing `pkg-config`; important symbols are conditional `GLIB_SUBDIR`, `SUBDIRS`, Windows-specific `AM_CPPFLAGS` path escaping, `bin_PROGRAMS = pkg-config`, `HOST_TOOL` install hooks, and `DISTCHECK_CONFIGURE_FLAGS = --with-internal-glib`. Dependencies: automake conditionals from `configure.ac`, `Makefile.sources`, and optional internal `glib`; integration role is wiring compilation, docs/manpage distribution, gcov, and host-prefixed tool installation. Risks/study notes: distribution is intentionally coupled to internal glib, and the host-tool hooks manipulate installed symlinks directly.
