# Research: sources/lttng-tools/tests/utils/Makefile.am

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/Makefile.am`
- Purpose: Automake manifest for test utilities, TAP helpers, XML tools, Python support files, and Babeltrace 2 plugins.
- Important symbols/configuration: `SUBDIRS = . testapp`, `EXTRA_DIST`, `noinst_LTLIBRARIES`, `noinst_PROGRAMS`, `bt2_plugins_lttngtest_la_*`, `all-local`/`clean-local` copy rules for out-of-tree builds.
- Dependencies: `libxml2`, `babeltrace2`, vendored `fmt`, libtool modules.
- Integration role: wires reusable test support artifacts into the build, and explicitly overrides default hidden visibility for the loadable BT2 plugin.
- Risks/study notes: the plugin is built with `-rpath / -avoid-version -module`, so symbol visibility and module loading semantics are intentional. OOT build copying means test scripts are treated as runtime artifacts, not just sources.
