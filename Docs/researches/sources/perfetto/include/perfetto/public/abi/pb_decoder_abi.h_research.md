# Research: sources/perfetto/include/perfetto/public/abi/pb_decoder_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/pb_decoder_abi.h`
- Purpose: C ABI for streaming decode of protobuf buffers one field at a time.
- Key symbols: `PerfettoPbDecoder`, `PerfettoPbDecoderStatus`, `PerfettoPbDecoderField`, `PerfettoPbDecoderParseField`, `PerfettoPbDecoderSkipField`.
- Dependencies/integration: wrapped by `public/pb_decoder.h`; field union mirrors wire-type-specific payload views.
- Risks/study notes: only a flat field parser; nested messages stay opaque as delimited slices; callers must inspect `status` and `wire_type` carefully before reading union members.
