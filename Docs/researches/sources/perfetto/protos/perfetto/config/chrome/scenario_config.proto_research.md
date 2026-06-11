# Research: sources/perfetto/protos/perfetto/config/chrome/scenario_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/chrome/scenario_config.proto`
Defines the Chrome field-tracing scenario DSL: `TriggerRule`, `NestedScenarioConfig`, `ScenarioConfig`, `ChromeFieldTracingConfig`, and `TracingTriggerRulesConfig`, importing `trace_config.proto`. Important symbols include trigger `oneof` variants (`manual_trigger_name`, histogram, repeating interval), rule timing fields (`delay_ms`, `activation_delay_ms`), scenario lifecycle rule sets (`start_rules`, `stop_rules`, `upload_rules`, `setup_rules`), `nested_scenarios`, `trace_config`, and `use_system_backend`. Integration role is high-level orchestration of tracing enrollment, activation windows, uploads, and nested journeys. Risks are semantic complexity and state interactions: overlapping rules, delayed activation, and nested scenario transitions can be easy to misconfigure.
