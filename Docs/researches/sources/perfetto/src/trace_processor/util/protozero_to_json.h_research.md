# Research: sources/perfetto/src/trace_processor/util/protozero_to_json.h

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/protozero_to_json.h`
- Purpose: small public surface for converting protozero messages into JSON with selectable formatting and metadata/error emission.
- Important symbols: `Flags` enum (`kPretty`, `kInlineErrors`, `kInlineAnnotations`) and two `ProtozeroToJson` overloads for `ConstBytes` versus `std::vector<uint8_t>`.
- Dependencies: only exposes `DescriptorPool` and `protozero::ConstBytes`; implementation details stay hidden.
- Integration role: convenience API for trace-processor code that already has a descriptor pool and wants schema-informed JSON without dealing with lower-level serializers.
- Risks: header comment says “text proto format string”, but the API is JSON; that comment drift could confuse readers.
- Study notes: flags are bitwise-combinable; the API always returns a string rather than a status/error object, so consumers must inspect inline error output if they care about malformed data.
