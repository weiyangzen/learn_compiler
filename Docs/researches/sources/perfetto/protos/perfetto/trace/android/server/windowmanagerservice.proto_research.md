# Research: sources/perfetto/protos/perfetto/trace/android/server/windowmanagerservice.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/server/windowmanagerservice.proto`
Purpose: the largest Android WM/Winscope schema, covering full dumps and ProtoVM-friendly patches. Key symbols: `WindowManagerServiceDumpProto`, `WindowManagerServicePatchProto`, many nested WM object protos (`DisplayContentProto`, `TaskProto`, `ActivityRecordProto`, `WindowStateProto`, `Insets*`, identifiers, policy, keyguard, display policy, etc.), many deprecated fields, privacy annotations, `typedef` annotations, and token redundancies for ProtoVM processing. Dependencies: extensive imports from app/content/graphics/view/privacy/typedef/server subtrees. Integration role: primary structured representation of WindowManager state for full dumps, incremental patches, and Winscope integration. Risks/study: high compatibility burden due to many deprecated/reserved fields; patch vs full dump shapes differ, and many child relationships are polymorphic via wrapper messages rather than strict inheritance.
