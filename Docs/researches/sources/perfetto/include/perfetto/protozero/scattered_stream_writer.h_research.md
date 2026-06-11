# Research: sources/perfetto/include/perfetto/protozero/scattered_stream_writer.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/scattered_stream_writer.h`
- Purpose: append-only writer over possibly non-contiguous storage, abstracting chunk transitions for protobuf encoding.
- Key symbols: `Delegate` with `GetNewBuffer` and patch tracking (`AnnotatePatch`, `kPatchSize`); write APIs (`WriteByte`, `WriteBytes`, `ReserveBytes`, `Rewind`, `Reset`, `Extend`); accounting via `written_previously_`.
- Dependencies/integration: used by protozero/public protobuf encoders; delegate owns chunk acquisition and deferred patch relocation.
- Risks/study notes: fast paths assume correct initialization and sufficient space; `WriteBytes` suppresses UBSan around null-pointer arithmetic for speed; `ReserveBytes` requires requested size to fit a single delegate chunk.
