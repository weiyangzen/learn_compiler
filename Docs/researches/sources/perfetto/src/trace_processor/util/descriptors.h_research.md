# Research: sources/perfetto/src/trace_processor/util/descriptors.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/descriptors.h`
Purpose: declares the in-memory protobuf descriptor model used by trace processor for late-bound proto introspection and descriptor-set loading. Key symbols are `FieldDescriptor`, `ProtoDescriptor`, `DescriptorPool`, `ExtensionTypeCheck`, and `CanonicalDescriptorPair`; `DescriptorPool` owns descriptor vectors/maps, resolves short type names, merges descriptor sets, and compares re-declared extension target types structurally. Dependencies are `protozero::ConstBytes`, `base::Status`, and Perfetto logging; integration point is any code needing descriptor lookup by full name/tag and serialized descriptor-set export. Risks/study notes: `FindFieldByName` is linear over fields, structural equality must handle cycles and rename cases correctly, and deferred extension checks indicate real complexity around package renames and extension compatibility.
