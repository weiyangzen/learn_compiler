# Research: sources/lttng-tools/tests/regression/ust/java-jul/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-jul/Makefile.am`
- Purpose: packages the JUL Java source and helper scripts, and conditionally compiles/distributes Java sources when the JUL agent is enabled.
- Important symbols/configuration: `TEST_JAVA_JUL_AGENT` gates `dist_noinst_JAVA`; `static_file` copies scripts into builddir; `clean-local` removes `.class` files.
- Dependencies/integration: combines shell-based and Java-based test assets.
- Risks/study notes: build/test behavior changes with Java-agent configure options.
