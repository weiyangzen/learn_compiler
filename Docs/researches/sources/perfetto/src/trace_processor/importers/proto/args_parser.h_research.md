# Research: sources/perfetto/src/trace_processor/importers/proto/args_parser.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/args_parser.h`
Declares the storage-backed proto-args delegate API used by generic proto-to-args parsing. Key symbols are `Key`, all `Add*` overrides, array index helpers, timestamp/sequence-state accessors, and protected `GetInternedMessageView`. Integration role is adapter glue between generic proto decoding and trace-processor storage interners. Study note: constructor injects packet timestamp, storage, inserter, and optional sequence state, so lifetime/ownership stay external.
