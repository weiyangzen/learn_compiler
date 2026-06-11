# Research: sources/perfetto/src/tracing/service/trace_buffer_v2.h

Source group: `group-007556-8572ba19b71e`
Grouped report: `Docs/researches/groups/group-007556-8572ba19b71e_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer_v2.h`
Purpose: declaration and in-file design guide for `TraceBufferV2` and its internal chunk/sequence/fragment reader machinery.

Important symbols/configuration:
- `internal::TBChunk` is the on-buffer storage format: 16-byte header, aligned to 16 bytes, storing `chunk_id`, merged producer/writer key, nominal size, valid payload size, unread payload count, flags, and a debug checksum.
- `TBChunk::OuterSize()` defines allocation/padding layout and is foundational to wrap/overwrite behavior.
- `SequenceState` holds per-sequence ordering and loss-tracking state; `last_chunk_consumed` is specifically for gap detection and recommit policy.
- `Frag` encodes one parsed packet fragment with explicit type (`Whole`, `Begin`, `Continue`, `End`).
- `FragIterator`, `ChunkSeqIterator`, and `ChunkSeqReader` separate tokenization, sequence traversal, and high-level packet consumption responsibilities.
- `TraceBufferV2::Vm` models ProtoVM attachment keyed by data source name + program hash with a producer ID set.
- `buf_type()` returns `kV2`.

Dependencies:
- Public tracing types: `TracePacket`, `Slice`, `TraceStats`, `ClientIdentity`, `basic_types`.
- Base/runtime utilities: paged memory, queues, hash maps, flat sets, thread annotations, logging.
- Service-side helpers: `Histogram`, `TraceBuffer`.

Integration role:
- The header is both API contract and implementation map; comments explain ordering guarantees, incomplete-chunk semantics, overwrite behavior, and clone expectations.
- Internal classes are nested under `internal` but still tightly coupled through friendship, reflecting an implementation intended for local compilation-unit cohesion rather than broad reuse.

Risks:
- Comments reveal a number of intentionally nontrivial semantics: reads are destructive, sequence FIFO is guaranteed only within `{ProducerID, WriterID}`, clone resets read iterators, and incomplete chunks block progress until recommit.
- `TBChunk` layout compatibility with shared-memory chunk patch offsets is important even though the struct itself is not ABI-stable.
- Some implementation assumptions are explicit and fragile, such as stable `SequenceState*` pointers from `unordered_map` usage patterns and chunk alignment/padding rules.

Study notes:
- This header is the best quick orientation for V2 architecture before reading the `.cc`.
- The most important abstractions to memorize are: ring buffer stores `TBChunk`s by physical order, `SequenceState.chunks` stores logical order, and `ChunkSeqReader` bridges the two during reads/overwrites.
- ProtoVM support is integrated at buffer level, not as a separate eviction observer.
