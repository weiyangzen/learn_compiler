# Research: sources/lttng-tools/src/bin/lttng-sessiond/domain.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/domain.cpp`
- Purpose: implements small `domain` helpers and exception constructors.
- Important symbols: `_make_default_metadata_channel_configuration()` bakes default metadata buffer/timer settings from global defaults; exception constructors format user-facing messages for missing channel/map-channel lookups.
- Dependencies: defaults helpers and config types from `domain.hpp`.
- Integration role: supplies default metadata channel config for every new domain and standardized lookup-failure exceptions.
- Risks: metadata defaults are fixed here, so behavior changes require editing this constructor path rather than only public defaults.
- Study notes: the file is small, but `_make_default_metadata_channel_configuration()` is the domain-level default policy source.
