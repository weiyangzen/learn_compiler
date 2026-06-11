# Research: sources/lttng-tools/tests/vendor/Makefile.am

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/vendor/Makefile.am`
**Purpose:** packages vendored third-party test assets into distributions. **Key symbols:** `EXTRA_DIST = $(srcdir)/ctypeslib2/* REUSE.toml`. **Deps/integration:** Automake-only packaging metadata; no build rules here. **Risks/study:** vendor tree is carried for distribution completeness, not native build integration.
