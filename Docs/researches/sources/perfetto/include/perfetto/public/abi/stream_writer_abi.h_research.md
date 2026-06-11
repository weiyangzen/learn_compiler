# Research: sources/perfetto/include/perfetto/public/abi/stream_writer_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/stream_writer_abi.h`
- Purpose: ABI representation of a proto stream writer over a current chunk plus slow-path helper calls.
- Key symbols: `PerfettoStreamWriter` layout (`impl`, `begin`, `end`, `write_ptr`, `written_previously`); update/new-chunk/append/reserve/patch functions; `PERFETTO_STREAM_WRITER_PATCH_SIZE`.
- Dependencies/integration: backing for `public/stream_writer.h`, `pb_msg.h`, heap-buffer APIs, and data-source packet emission.
- Risks/study notes: struct layout is explicitly public and therefore ABI-critical; callers may manipulate `write_ptr`, so implementation must tolerate mixed inline/ABI operations.
