# Research: sources/perfetto/include/perfetto/ext/profiling/smaps.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/profiling/smaps.h`
Declares `ParseAndSerializeSmaps(FILE*, const protos::gen::SmapsConfig&, protos::pbzero::SmapsPacket*)`. Dependencies are generated config and output protobuf headers, so this is a narrow bridge from text `/proc/.../smaps` parsing to Perfetto trace serialization. Risk/study point: API is write-into-caller-owned `SmapsPacket*`, with no error/status channel visible in the signature.
