# Research: sources/lttng-tools/src/common/io-hint.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/io-hint.hpp`
- Purpose: declares the I/O hint APIs.
- Important symbols/config: synchronous flush, async flush, and flush-plus-dont-need helpers under `lttng::io`.
- Dependencies/integration/risks: simple interface; semantics are advisory and platform-dependent.
