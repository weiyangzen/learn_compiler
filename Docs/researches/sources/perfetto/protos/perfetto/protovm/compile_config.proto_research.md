# Research: sources/perfetto/protos/perfetto/protovm/compile_config.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/protovm/compile_config.proto`
Purpose: high-level compiler configuration schema for translating path-based commands into low-level ProtoVM instructions. Key symbols: `CompileConfig` (`root_message`, repeated `CompileCommand`), `CompileCommand` oneof (`del`, `enter_scope`, `merge`, `set`) plus `AbortLevel`, and per-command payloads with repeated `src`/`dst` path segments and optional key/recursive flags. Dependencies/integration: built by the dedicated `compile_config_@TYPE@` target; comments imply the output feeds `VmProgram/VmInstruction` generation even though those types are not shown here. Risks/study notes: protobuf cannot enforce path validity or command semantics, so compiler-side validation is essential; repeated string paths are flexible but make refactoring and typo detection harder.
