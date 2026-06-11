# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/Makefile.am

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/Makefile.am`
**Purpose:** Automake recipe for constructor-order test apps and helper libraries in both static-archive and shared-library layouts. **Key configuration:** `WARN_FLAGS` suppress tracepoint-header warnings, `FORCE_SHARED_LIB_OPTIONS` forces noinst shared libs when shared builds are enabled, and `NO_SHARED` gates `.so` variants. **Deps/integration:** builds probe-definition/provider libs (`libtp-*`), four test executables (`gen-ust-events-*`), and `uses_heap`, linking against `$(UST_LIBS)`, `libtestutils.la`, and `$(DL_LIBS)`. **Risks/study:** build matrix intentionally exercises archive vs shared-provider resolution; when debugging failures, map each executable to the matching `tp-*` libraries.
