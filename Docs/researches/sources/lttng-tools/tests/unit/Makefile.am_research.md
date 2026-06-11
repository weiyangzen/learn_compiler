# Research: sources/lttng-tools/tests/unit/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/Makefile.am`
Purpose: central unit-test build matrix for C/C++ and optional Python `liblttngctl` tests. It defines test binaries, links against internal libraries, generates Python bindings with `clang2py` when available, and copies support scripts for OOT builds.
Study notes: important configuration includes `include $(top_srcdir)/aminclude_static.am`, `LOG_DRIVER`, conditional `HAVE_LIBLTTNG_UST_CTL` / `HAVE_CLANG2PY`, and many per-test `*_LDADD` settings. Risk is high coupling to internal library partitioning and generated binding availability.
