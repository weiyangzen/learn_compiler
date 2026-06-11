# Research: sources/perfetto/src/protozero/filtering/filter_util.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_util.cc`
- Purpose: host-side schema loader and translator from protobuf descriptors/annotations to internal message graphs and emitted filter bytecode/text output.
- Important symbols/functions: `ProtoFilterOptions`, `ReadProtoFilterAnnotation`, `LoadMessageDefinition`, `LoadFromDescriptorSet`, `ParseProtoDescriptor`, `Dedupe`, `PrintAsText`, `GenerateFilterBytecode`, `LookupField`.
- Annotation handling: reads `proto_filter` extension flags for `semantic_type`, `filter_string`, `passthrough`, `allow_v2_with_semantic_type`, `allow_v1_with_filter_string`. `passthrough` coerces message fields to apparent `bytes`.
- Integration role: bridges schema metadata to runtime bytecode. `GenerateFilterBytecode()` walks sorted field maps, emits nested fields, filter-string fields, and coalesced contiguous simple-field ranges.
- Dependencies: libprotobuf importer/descriptor APIs, Perfetto logging/string helpers, generated semantic-type names, `FilterBytecodeGenerator`, `FilterBytecodeParser`, `MultiFileErrorCollectorImpl`.
- Risks: `LoadMessageDefinition` assumes `root_file` import succeeded before dereferencing; dedupe intentionally only considers leaf messages without nested/filter-string fields and compares only field ID sets, not field types or annotations; `PrintAsText` with bytecode trusts `QueryResult` for reachability and filtering semantics.
- Study notes: `Dedupe()` changes nested descriptor pointers and removes unreferenced nodes from the owning `std::list`, so stable pointers are required and preserved.
