# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events.cpp`
**Purpose:** configurable event generator for the rich `tp:tptest` schema, with extensive synchronization hooks used by shell tests. **Key symbols/config:** `long_options[]`, `generate_repeating_test_pattern`, booleans `emit_end_event`, `emit_event_with_empty_field_name`, `emit_blob_events`, and per-iteration sync via `create_file`, `wait_on_file`, `delete_file`. **Deps/integration:** includes `signal-helper.hpp`, `utils.h`, `c_string_view`, network byte-order helpers, and defines probes from `gen-ust-events-tp.h`; emits the full field set plus optional blob and empty-field-name events. **Risks/study:** intentionally aborts if positional args remain, which protects older scripts from silent hangs; file-path options are heap-duplicated and freed, so this app is the canonical sync-pattern reference for other testapps.
