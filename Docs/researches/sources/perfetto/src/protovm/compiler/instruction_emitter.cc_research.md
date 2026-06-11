# Research: sources/perfetto/src/protovm/compiler/instruction_emitter.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/compiler/instruction_emitter.cc`
- Purpose: lowers higher-level compiler intents into `VmInstruction` trees by appending `select`, `set`, `merge`, `del`, and register-load patterns into a `VmProgram`.
- Key symbols: `InstructionEmitter::Scope` abstracts “current instruction/program + src/dst proto descriptors”; `Select` and `SelectByKey` emit cursor navigation; `MergeByKey`/`DeleteByKey` use fixed `REGISTER_ID = 0` to bridge src key reads into dst map-style selection.
- Dependencies/integration: depends on `DescriptorPool` / `ProtoDescriptor` lookup from trace processor metadata and on `vm_program.pbzero` encoding; recursive `Merge(..., is_recursive=true)` walks message descriptors and skips deprecated/repeated submessages.
- Risks/study notes: recursive merge assumes `dst.src_proto == dst.dst_proto` and crashes on mismatch via `PERFETTO_CHECK`; map selection is modeled as a path component with `map_key_field_id` instead of a normal field id; missing field/type descriptors are recoverable `ErrStatus`, but malformed scope state is treated as fatal.
