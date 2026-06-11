# Research: sources/perfetto/protos/perfetto/config/chrome/chrome_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/chrome/chrome_config.proto`
Defines `ChromeConfig`, the notable exception in this tree that is intended to generate a normal C++ class rather than lazy opaque bytes. Important fields are raw `trace_config`, privacy toggles, `convert_to_legacy_json`, `ClientPriority`, `json_agent_label_filter`, and `event_package_name_filter_enabled`. Integration role is configuring the Chrome-side tracing bridge, including legacy JSON output and privacy-sensitive field suppression. Risks include larger compatibility surface because this proto bypasses the generic lazy-config path.
