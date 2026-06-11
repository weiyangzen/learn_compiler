# Research: sources/lttng-tools/include/version.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/version.hpp`
Thin wrapper that includes generated `version.i`. Its purpose is to expose stable build/version macros from a generated header without embedding them here. Integration role is purely build metadata plumbing. Risk is external: consumers require the build to have generated `version.i`.
