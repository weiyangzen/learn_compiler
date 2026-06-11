# Research: sources/perfetto/src/protovm/compiler/instruction_emitter.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/compiler/instruction_emitter.h`
- Purpose: public interface for the ProtoVM compiler backend that converts logical compile steps into serialized VM bytecode structure.
- Key symbols: `Scope` carries current output node plus active src/dst schema context; public methods cover navigation (`Select`, `SelectByKey`) and mutation templates (`Set`, `Merge`, `MergeByKey`, `DeleteIfPresent`, `DeleteByKey`); `kDefaultAbortLevel` is `SKIP_CURRENT_INSTRUCTION_AND_BREAK_OUTER`.
- Dependencies/integration: tied to `protos::pbzero::VmInstruction` / `VmProgram` and trace-processor descriptor APIs; consumers need an external `DescriptorPool`.
- Risks/study notes: API exposes raw protobuf builder pointers inside `Scope`, so lifetime is coupled to caller-owned pbzero objects; `Field` encodes both field number and nested message descriptor, which is central to path resolution.
