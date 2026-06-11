# Research: sources/perfetto/include/perfetto/public/pb_msg.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/pb_msg.h`
- Purpose: inline protobuf message writer built on `PerfettoStreamWriter`, including nested-message size backpatching.
- Key symbols: `PerfettoPbMsgWriter`, `PerfettoPbMsg`, `PerfettoPbMsgInit`, `Patch/PatchStack`, append helpers for bytes/varints/fixed/types, `BeginNested`, `EndNested`, `Finalize`; `PROTOZERO_MESSAGE_LENGTH_FIELD_SIZE` fixed at 4.
- Dependencies/integration: central public serialization primitive used by generated `.pzc.h` setters, data-source registration, packed helpers, and likely other manual serializers.
- Risks/study notes: nested messages reserve a fixed 4-byte redundant varint slot and backfill later; `PatchStack` handles reserved size fields that reside in the current chunk before chunk rollover; `Finalize` recursively closes open nested messages, so callers must avoid double-ending manually.
