# Research: sources/perfetto/src/shared_lib/pb_decoder.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/pb_decoder.cc`
Purpose: low-level C ABI protobuf field iterator/skipper.

- Important symbols: `PerfettoPbDecoderParseField`, `PerfettoPbDecoderSkipField`, helper `Uint64RepresentableIn`.
- Dependencies: `perfetto/public/abi/pb_decoder_abi.h`, `perfetto/public/pb_utils.h`, `protozero/proto_utils.h`.
- Integration role: parses protobuf wire format without schema knowledge for the public C API and tests.
- Risks: only supports varint, length-delimited, fixed32, and fixed64 wire types; unsupported/invalid tags yield `ERROR`. Bounds checks are explicit and defensive, but callers must stop on error. Delimited lengths must fit `size_t`.
- Study notes: fixed-width parsing is manually little-endian; the code never allocates and advances `decoder->read_ptr` in place.
