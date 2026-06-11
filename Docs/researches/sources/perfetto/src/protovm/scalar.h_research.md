# Research: sources/perfetto/src/protovm/scalar.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/scalar.h`
- Purpose: compact representation of scalar protobuf field values plus original wire type.
- Key symbols: factories `Fixed32`, `Fixed64`, `VarInt`; equality operators compare both type and value.
- Dependencies/integration: shared by `RoCursor`, `RwProtoCursor`, and node variant.
- Risks/study notes: no signedness or zigzag interpretation layer here; consumers work at raw wire-type/value level.
