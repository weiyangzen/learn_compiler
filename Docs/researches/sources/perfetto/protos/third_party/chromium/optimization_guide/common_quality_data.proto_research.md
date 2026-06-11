# Research: sources/perfetto/protos/third_party/chromium/optimization_guide/common_quality_data.proto

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/chromium/optimization_guide/common_quality_data.proto`
- Purpose: shared schema library for Optimization Guide “quality data,” especially Annotated Page Content, accessibility snapshots, autofill/form metadata, frame/document identity, agent-container rules, and related enums.
- Important symbols: `AnnotatedPageContent` and its tree (`ContentNode`, `ContentAttributes`, `Geometry`, `InteractionInfo`, `FrameData`, `DocumentIdentifier`, `PopupWindow`), accessibility snapshot types (`AXTreeUpdate`, `AXNodeData`, AX enums), page/form/media/tool metadata, and policy/config types (`AgentContainerConfig`, `LocationRule`, `RuleMetadata`).
- ABI/schema details: `edition = "2023"`, `LITE_RUNTIME`, explicit field presence broadly used, many enums with large stable value sets, multiple deprecated/reserved fields, and several comments tying values to Mojo/Blink/Autofill definitions.
- Dependencies: standalone within this subset, but clearly designed as a shared import base for `actions_data.proto` and other Optimization Guide features.
- Integration role: provides the observation vocabulary that browser-agent actions target and that results return. It also encodes security scoping and actuation rules for agent execution.
- Risks: extremely broad schema with many “must stay in sync” relationships to Chromium internals. Coordinate spaces differ across fields (`viewport` DIPs vs physical pixels vs page coordinates), which is a practical integration hazard for action execution and screenshot redaction.
- Study notes: prioritize `AnnotatedPageContent`, `DocumentIdentifier`, `Geometry`, `InteractionInfo`, `FrameData`, and `AgentContainerConfig` for understanding cross-file behavior. Many enums are exhaustive mirrors of accessibility/autofill systems and are mostly reference data.
