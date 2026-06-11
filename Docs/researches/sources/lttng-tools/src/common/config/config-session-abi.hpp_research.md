# Research: sources/lttng-tools/src/common/config/config-session-abi.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/config/config-session-abi.hpp`
- Purpose: declares the exported string constants forming the XML/session configuration vocabulary and some externally visible ABI names.
- Important symbols: large set of `extern const char *const config_element_*`, `config_domain_type_*`, `config_buffer_type_*`, `config_event_type_*`, `config_event_context_*`, many marked `LTTNG_EXPORT`.
- Dependencies/integration: this is ABI/schema-relevant: serializers/parsers and external consumers rely on exact token names for config files and machine interfaces.
- Risks/study notes: additions/renames are compatibility-sensitive; the header is effectively a schema dictionary for session configuration and should be reviewed alongside any config-format evolution.
