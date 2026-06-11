# Research: sources/pkg-config/pkg-config-guide.html

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/pkg-config-guide.html`
- Purpose: end-user/developer documentation source explaining `.pc` file structure, dependency semantics, CLI usage, and Autoconf macros.
- Important content: documents `Name`, `Description`, `URL`, `Version`, `Requires`, `Requires.private`, `Conflicts`, `Cflags`, `Libs`, `Libs.private`; explains overlinking/static-link behavior and `PKG_CONFIG_PATH`.
- Dependencies: static XHTML 1.0 Transitional document with inline CSS only.
- Integration role: shipped documentation for the `pkg-config` toolchain and macro ecosystem in this subtree.
- Risks/study notes: references older project URLs and Autoconf idioms; still useful as a design map because it matches concepts implemented in `parse.c`, `pkg.c`, and `pkg.m4.in`.
