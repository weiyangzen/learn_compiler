# Research: sources/lttng-ust/tools/Makefile.am

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/lttng-ust/tools/Makefile.am`
- Purpose: Automake fragment declaring installed tool scripts.
- Important symbols/config: `dist_bin_SCRIPTS = lttng-gen-tp`.
- Dependencies/integration: ties the `lttng-gen-tp` script into `make dist` and installation under `bindir`.
- Risks/study notes: extremely small, but packaging/install behavior depends on Automake conventions elsewhere.
