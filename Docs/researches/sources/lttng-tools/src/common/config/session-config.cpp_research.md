# Research: sources/lttng-tools/src/common/config/session-config.cpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/config/session-config.cpp`
- Purpose: implements XML session config serialization helpers and the full XML-to-runtime loader for LTTng sessions, domains, channels, events, contexts, trackers, snapshot outputs, and rotation schedules.
- Important symbols/configuration: a large set of `config_element_*` / `config_*` string constants define the XML vocabulary; `encoded_string` wraps `xmlBuffer` ownership for UTF-8-safe writes; `session_config_validation_ctx` owns libxml schema parser/validator state; `config_writer_*` exposes a small XML writer API; `config_load_session()` is the public entry point.
- Dependencies: heavy use of libxml2 (`xmlTextWriter`, schema validation, DOM traversal), LTTng control APIs (`lttng_create_session_ext`, `lttng_enable_channel`, `lttng_enable_event_with_exclusions`, tracker/session descriptor/snapshot/rotation APIs), and internal helpers like `lttng_dynamic_buffer`, `lttng_secure_getenv`, `utils_get_home_dir`, `utils_get_rundir`.
- Integration role: this is the bridge between persisted `.lttng` XML files and live session daemon state. It validates configs against the XSD, creates/destroys sessions, applies overrides, then materializes channels/events/contexts/trackers in dependency order.
- Risks: parsing is long and schema-driven, so maintenance cost is high when XML vocabulary evolves; `process_channel_attr_node()` treats any non-recognized trailing child as `contexts`, relying on XSD to reject unexpected nodes; `load_session_from_path()` autoload system-path branch formats `path_buf` but, on success, assigns `path_ptr = sys_path.get()` instead of `path_buf`, which looks like a real path-selection bug; the `__cpluslus` typo means the `extern "C"` guard is ineffective in C++ builds.
- Study notes: follow the control flow `config_load_session()` -> `load_session_from_path()` -> `load_session_from_file()` -> `process_session_node()` -> `process_domain_node()`; the code clearly separates creation-time event enabling from final enable/disable state reconciliation (`CREATION` vs `ENABLE`).
