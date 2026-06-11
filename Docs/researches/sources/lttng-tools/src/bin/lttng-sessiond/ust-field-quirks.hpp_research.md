# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-field-quirks.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-field-quirks.hpp`
- Purpose: defines compatibility flags for decoding older or irregular UST field encodings.
- Important symbols: `enum class ctl_field_quirks` currently only exposes `UNDERSCORE_PREFIXED_VARIANT_TAG_MAPPINGS`; bitwise `operator&` and `operator|` are provided.
- Dependencies/integration: consumed by field-conversion logic, especially variant choice/name matching.
- Risks/study notes: flags are plain bitmasks over `unsigned int`; there is no `operator!`/helper API, so callers use explicit `static_cast<bool>(quirks & FLAG)` patterns.
