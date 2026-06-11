# Research: sources/lttng-tools/src/lib/Makefile.am

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/lib/Makefile.am`
- Purpose: top-level Automake dispatch for library subdirectories.
- Important symbols/configuration: conditional `SUBDIRS += lttng-ctl` under `BUILD_LIB_LTTNG_CTL`; conditional `SUBDIRS += tpp` under `HAVE_LIBLTTNG_UST_CTL`.
- Dependencies: Autotools conditionals defined by configure-time feature detection.
- Integration role: controls which libraries are built in this subtree based on feature configuration.
- Risks: build graph changes with configure flags, so downstream packaging or ABI expectations must account for optional omission of `lttng-ctl` or `tpp`.
- Study notes: this file is minimal but shows that UST control support gates an additional `tpp` library build.
