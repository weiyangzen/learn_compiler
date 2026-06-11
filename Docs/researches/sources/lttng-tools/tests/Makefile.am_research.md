# Research: sources/lttng-tools/tests/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/Makefile.am`
- Top-level Automake driver for the `tests/` tree.
- `SUBDIRS` is populated only when `BUILD_TESTS` is enabled; otherwise `check-am` prints a configure-time warning instead of running tests. When `HAVE_PGREP` is set, `check-am` runs `tests/utils/warn_processes.sh`.
- `EXTRA_DIST = README.adoc`; `all-local`/`clean-local` copy that file into/out of out-of-tree build directories.
- Integration-wise this is the entry point that decides whether the whole test hierarchy participates in the build. Risk is mostly maintenance duplication: several subtrees repeat the same copy/clean pattern.
