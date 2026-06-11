# Research: sources/perfetto/src/protovm/ro_cursor.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/ro_cursor.cc`
- Purpose: read-only cursor over arbitrary protobuf bytes/fields without schema knowledge.
- Key symbols: `EnterField`, `EnterRepeatedFieldAt`, `IterateRepeatedField`, `IsScalar`, `IsBytes`, `GetScalar`, `GetBytes`; nested `RepeatedFieldIterator` scans decoder fields lazily by id.
- Dependencies/integration: built on `protozero::Field`, `ProtoDecoder`, and Proto wire-type utilities; used as VM src cursor.
- Risks/study notes: repeated-field access is linear scan every time; `EnterRepeatedFieldAt` stores `field.as_bytes()` rather than the raw field object, so child navigation assumes repeated elements are length-delimited messages; wrong wire type is an abort, missing field is a recoverable error.
