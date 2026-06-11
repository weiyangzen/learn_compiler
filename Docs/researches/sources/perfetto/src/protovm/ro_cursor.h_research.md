# Research: sources/perfetto/src/protovm/ro_cursor.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/ro_cursor.h`
- Purpose: declares read-only protobuf traversal API exposed to parser/executor/tests.
- Key symbols: `data_` is `variant<ConstBytes, Field>`, enabling cursor to point at whole-message bytes or a specific field.
- Dependencies/integration: relies on `error_handling` and `Scalar`.
- Risks/study notes: no schema cache or indexing; all navigation is by field number and wire type only.
