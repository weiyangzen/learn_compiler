# Research: sources/perfetto/include/perfetto/protozero/packed_repeated_fields.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/packed_repeated_fields.h`
Utilities for building packed repeated-field payloads before handing them to generated setters. `PackedBufferBase` provides large on-stack storage with heap growth, while `PackedVarInt` and `PackedFixedSizeInt<T>` append encoded elements. Integration role is encoding convenience with low allocation overhead; risk is non-copyability and manual accumulation semantics rather than direct streaming into a message.
