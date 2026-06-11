# Research: sources/perfetto/src/protozero/descriptor_diff/descriptor_diff.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/descriptor_diff/descriptor_diff.cc`
- Purpose: computes set difference between two serialized `FileDescriptorSet`s by file name.
- Key symbols: internal `GetFiles` extracts file names from descriptor bytes; `DescriptorDiff` streams through minuend fields and skips `file` entries already present in subtrahend.
- Dependencies/integration: uses `protozero::ProtoDecoder`, generated `descriptor.pbzero`, and Perfetto `StatusOr` macros.
- Risks/study notes: matching is name-only, so differing contents with same name are treated as duplicates; unknown top-level fields are preserved verbatim, which keeps nonstandard extensions intact.
