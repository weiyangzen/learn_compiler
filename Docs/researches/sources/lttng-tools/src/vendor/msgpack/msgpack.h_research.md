# Research: sources/lttng-tools/src/vendor/msgpack/msgpack.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/msgpack.h`
- Purpose: umbrella header exporting the public vendored msgpack C API surface.
- Important symbols/config: re-exports `util.h`, `object.h`, `zone.h`, `pack.h`, `unpack.h`, `sbuffer.h`, `vrefbuffer.h`, and `version.h`.
- Dependencies/integration/risk: no logic; integration role is stable include entrypoint. Risk is mostly include-path consistency because it hardcodes `vendor/msgpack/...` includes.
