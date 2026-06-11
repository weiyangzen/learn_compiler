# Research: sources/perfetto/src/protozero/proto_decoder_unittest.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/proto_decoder_unittest.cc`
Purpose: extensive conformance/regression tests for iterator and typed decoders. Important coverage: strings, repeated/non-repeated semantics, packed repeated decoding for varint/fixed32/fixed64, malformed packed payloads, oversized fields, large field IDs, wire-type mismatch behavior, and move safety for inline-storage decoders. Risks/study notes: tests explicitly document protozero-specific behavior that diverges from fully permissive protobuf decoders, especially around packed fields and high field IDs.
