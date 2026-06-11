# Research: sources/perfetto/src/protozero/proto_decoder_fuzzer.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/proto_decoder_fuzzer.cc`
Purpose: fuzz entry point for parser robustness. Important behavior: walks raw fields with `ProtoDecoder` and instantiates both tiny and large `TypedProtoDecoder` variants to exercise parse-all-fields logic on arbitrary inputs. Study note: the `volatile` accumulator exists only to keep field reads alive under optimization.
