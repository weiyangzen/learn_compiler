# Research: sources/lttng-tools/tests/regression/ust/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/Makefile.am`
- Purpose: top-level Automake manifest for UST regression tests, defining which subdirectories build under `HAVE_LIBLTTNG_UST_CTL`.
- Important symbols/configuration: `SUBDIRS` is feature-gated, with `baddr-statedump` and `ust-dl` added only when `HAVE_OBJCOPY`; `EXTRA_DIST` copies a few standalone scripts into out-of-tree build directories via `all-local`.
- Dependencies/integration: ties many regression suites into the build; `clean-local` mirrors the copy behavior to keep build trees clean.
- Risks/study notes: feature guards mean test coverage varies with configure-time dependencies. The explicit copy pattern is repeated throughout the tree and is important for out-of-tree builds.
