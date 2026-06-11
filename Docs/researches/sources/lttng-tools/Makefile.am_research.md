# Research: sources/lttng-tools/Makefile.am

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-tools/Makefile.am`
Top-level Automake file for `lttng-tools`.

Important symbols/configuration:
`SUBDIRS = include doc src tests doc/examples`, with `extras` appended when `BUILD_EXTRAS` is enabled.
Distributes licenses, docs, version file, and test helper `.shellcheckrc`.
`all-local`/`clean-local` copy and remove test dependency files in out-of-tree builds.

Dependencies and integration:
This controls packaging/build traversal for the user-space tools project, not kernel modules.

Risks/study notes:
The `doc/examples` ordering comment is important: it depends on `src`, while `src` can depend on `doc` when embedded help is enabled.
