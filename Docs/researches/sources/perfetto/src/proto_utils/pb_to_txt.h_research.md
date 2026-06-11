# Research: sources/perfetto/src/proto_utils/pb_to_txt.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/pb_to_txt.h`
Declares the two native conversion entrypoints from binary proto bytes to textproto strings. It is intentionally narrow and message-specific. Study note: there is no generic API exposed here; descriptor/message selection is fixed by the implementation.
