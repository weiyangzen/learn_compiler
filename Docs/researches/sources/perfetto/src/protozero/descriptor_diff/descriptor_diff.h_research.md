# Research: sources/perfetto/src/protozero/descriptor_diff/descriptor_diff.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/descriptor_diff/descriptor_diff.h`
- Purpose: public API declaration and contract docs for descriptor set subtraction.
- Key symbols: `DescriptorDiff(std::string_view minuend, std::string_view subtrahend)`.
- Dependencies/integration: returns `perfetto::base::StatusOr<std::string>`.
- Risks/study notes: docs make clear output is another serialized `FileDescriptorSet`, not a textual diff.
