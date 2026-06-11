# Research: sources/lttng-tools/src/bin/lttng-sessiond/lttng-channel-from-config.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/lttng-channel-from-config.hpp`
- Purpose: declares the config-to-legacy-channel conversion helper and explains why it exists.
- Important symbols: `make_lttng_channel(const config::recording_channel_configuration&)`.
- Dependencies/configuration: depends on `common/ctl/memory.hpp` for the smart-pointer alias.
- Integration role: thin API boundary for code still expecting `lttng_channel`.
- Risks/study notes: comments are important here: this is explicitly transitional, and runtime statistics are not populated by this conversion.
