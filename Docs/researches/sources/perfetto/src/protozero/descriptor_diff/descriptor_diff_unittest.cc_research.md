# Research: sources/perfetto/src/protozero/descriptor_diff/descriptor_diff_unittest.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/descriptor_diff/descriptor_diff_unittest.cc`
- Purpose: validates descriptor diffing across empty, invalid, equal, unknown-field, and selective-removal cases.
- Key symbols: uses `HeapBuffered<FileDescriptorSet>` and pbzero decoders for inspection.
- Dependencies/integration: exercises the library without filesystem or CLI layers.
- Risks/study notes: tests confirm non-`file` fields survive unchanged and malformed field wire types cause failure.
