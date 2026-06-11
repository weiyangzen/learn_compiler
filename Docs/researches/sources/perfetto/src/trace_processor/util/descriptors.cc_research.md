# Research: sources/perfetto/src/trace_processor/util/descriptors.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/descriptors.cc`
- Purpose: descriptor-pool loader/resolver for protobuf descriptor sets, including nested messages/enums, extension fields, short-type resolution, structural compatibility checks, and uninterpreted option resolution.
- Important symbols: `CreateFieldFromDecoder`, `CheckExtensionField`, `AreFieldDescriptorsCompatible`, `AreEnumValuesCompatible`, `DescriptorPool::{ResolveShortType,DescriptorsStructurallyEqual,AddExtensionField,AddNestedProtoDescriptors,AddEnumProtoDescriptors,AddFromFileDescriptorSet,ResolveUninterpretedOption,SerializeAsDescriptorSet}`, plus `ProtoDescriptor` and `FieldDescriptor` constructors.
- Dependencies/integration: relies heavily on protozero decoders and descriptor protos; this is core infrastructure for any feature loading protobuf schemas at runtime, including the trace summary tests in this work item.
- Risks/study notes: merge logic allows additive schema evolution but guards against conflicting redefinitions; structural-equality checking handles recursive message graphs via canonical pair tracking; option resolution assumes single-segment uninterpreted option names and will fail on more complex option paths.
