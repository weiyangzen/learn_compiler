# Research: sources/lttng-tools/tests/regression/ust/multi-session/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-session/Makefile.am`
Purpose: automake glue for the `multi-session` regression script. It does not build binaries; it installs `test_multi_session` as `noinst_SCRIPTS` and copies it into out-of-tree build dirs.
Study notes: `all-local`/`clean-local` implement manual script mirroring, a repeated pattern across these test directories. Risk is low, but any new script must be added to both `noinst_SCRIPTS` and `EXTRA_DIST` or OOT builds will silently miss it.
