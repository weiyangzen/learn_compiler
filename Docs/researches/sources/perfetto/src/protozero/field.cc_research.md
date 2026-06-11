# Research: sources/perfetto/src/protozero/field.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/field.cc`
- Purpose: serializes a decoded protozero `Field` back into wire bytes.
- Key symbols: templated `SerializeAndAppendToInternal` used by string and `vector<uint8_t>` overloads; handles varint, fixed32, fixed64, and length-delimited fields.
- Dependencies/integration: relies on `proto_utils` tag/varint writers and little-endian assumptions.
- Risks/study notes: explicitly unsupported on big-endian architectures; unknown wire type is fatal, not recoverable.
