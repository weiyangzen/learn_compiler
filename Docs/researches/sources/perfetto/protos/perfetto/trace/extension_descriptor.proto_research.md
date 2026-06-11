# Research: sources/perfetto/protos/perfetto/trace/extension_descriptor.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/extension_descriptor.proto`
Purpose: transports descriptor sets for parsing `TrackEvent` extensions. Key symbols: `ExtensionDescriptor` with `oneof` uncompressed `FileDescriptorSet` or gzip-compressed bytes, plus optional debug `file_name`. Dependencies: imports `common/descriptor.proto`. Integration role: runtime descriptor side-channel enabling dynamic extension parsing. Risks/study: compressed and uncompressed forms are mutually exclusive; comments say `file_name` is non-functional debug metadata only.
