# Research: sources/perfetto/include/perfetto/public/pb_utils.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/pb_utils.h`
- Purpose: low-level public protobuf encoding/decoding helpers for C/C++ consumers.
- Key symbols: `PerfettoPbWireType`, `PerfettoPbMakeTag`, varint size constants, `PerfettoPbWriteVarInt`, `PerfettoPbWriteFixed32/64`, `PerfettoPbParseVarInt`, ZigZag encode/decode, float/double bit-cast helpers.
- Dependencies/integration: foundational for `pb_msg.h`, public decoder wrapper, and ABI bridging.
- Risks/study notes: parse returns `start` on failure, so callers must distinguish zero-byte advancement; right-shift assumptions are guarded with `static_assert` when available; comments on fixed64 helper say “fixed32” once, an obvious doc typo but not code impact.
