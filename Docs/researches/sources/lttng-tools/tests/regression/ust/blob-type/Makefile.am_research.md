# Research: sources/lttng-tools/tests/regression/ust/blob-type/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/blob-type/Makefile.am`
- Purpose: packages `test_blob_type.py`.
- Important symbols/configuration: `noinst_SCRIPTS`, `EXTRA_DIST`, and copy/cleanup hooks for out-of-tree builds.
- Dependencies/integration: script-only test manifest.
- Risks/study notes: no compiled inputs are declared here, so the Python test relies on external/in-tree test applications.
