# Research: sources/perfetto/protos/third_party/chromium/optimization_guide/actions_data.proto

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/chromium/optimization_guide/actions_data.proto`
- Purpose: defines Chromium Optimization Guide action/execution protocol for browser-agent style interaction, task control, observations, and results.
- Important symbols: action oneofs (`Action`, `Actions`), concrete actions (`ClickAction`, `TypeAction`, `ScrollAction`, tab/window/media/navigation/login/form/script-tool actions), result carriers (`ActionsResult`, `BrowserStartTaskResult`), observation models (`WindowObservation`, `TabObservation`), and task/security metadata (`TaskMetadata`, `SecurityMetadata`).
- ABI/schema details: `edition = "2023"`, `option optimize_for = LITE_RUNTIME`, explicit field presence on nearly all singular fields, extensive `Next ID` comments, and several reserved/deprecated slots. This is a wire protocol, not just an internal struct dump.
- Dependencies: imports `components/optimization_guide/proto/features/common_quality_data.proto`; reuses many shared types such as `Coordinate`, `DocumentIdentifier`, `AnnotatedPageContent`, `AgentContainerConfig`, `PageMetadata`, `ScriptToolResult`.
- Integration role: models an end-to-end browser actuation loop: start task, send actions, collect observations/screenshots/APC, return latency and tool results, and enforce origin/capability policies.
- Risks: because action routing depends on IDs (`tab_id`, `window_id`, DOM/content node IDs, document tokens), stale observations can invalidate later actions. Security semantics are partially encoded in comments, especially first-turn-only handling of `agent_container_config`.
- Study notes: the most important join points are `ActionTarget`, `DocumentIdentifier`, `ActionsResult.TabObservation`, and the reuse of APC types from `common_quality_data.proto`. Explicit presence matters for distinguishing unset vs intentionally-empty values.
