# Research: sources/perfetto/tools/print_descriptor.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/print_descriptor.py`
- Purpose: reads a binary `FileDescriptorSet` protobuf and prints its text-format representation.
- Important symbols: uses `google.protobuf.descriptor_pb2.FileDescriptorSet` and `MergeFromString`.
- Dependencies/integration: standalone inspection helper for generated `.descriptor` artifacts.
- Risks/study notes: no validation/error handling around parse failures; output shape is protobuf text format from the Python runtime, not a custom stable formatter.
