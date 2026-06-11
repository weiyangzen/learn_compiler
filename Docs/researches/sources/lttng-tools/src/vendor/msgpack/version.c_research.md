# Research: sources/lttng-tools/src/vendor/msgpack/version.c

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/version.c`
- Purpose: implements version query functions for the vendored msgpack library.
- Important symbols/config: `msgpack_version()`, `msgpack_version_major()`, `msgpack_version_minor()`, `msgpack_version_revision()` return macro-defined constants.
- Dependencies/integration/risk: depends on `msgpack.h`; low risk, but this is the only compiled source exposing version strings/ints.
