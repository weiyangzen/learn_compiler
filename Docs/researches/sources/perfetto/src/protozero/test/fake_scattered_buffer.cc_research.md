# Research: sources/perfetto/src/protozero/test/fake_scattered_buffer.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/fake_scattered_buffer.cc`
Purpose: test delegate implementation that allocates fixed-size heap chunks and exposes inspection helpers.

- Important symbols: local `ToHex`, `FakeScatteredBuffer::GetNewBuffer`, `GetChunkAsString`, `GetBytes`, `GetBytesAsString`.
- Dependencies: header counterpart, `gtest` for `ASSERT_LE`, heap allocation via `unique_ptr<uint8_t[]>`, string/stream formatting.
- Integration role: deterministic backing store for `ScatteredStreamWriter` unit tests and any code needing chunk-level introspection.
- Risks: `GetBytes` asserts bounds instead of returning error; test helper assumes chunks never shrink and remain valid for the test lifetime.
- Study notes: `GetNewBuffer` zero-fills chunks, which makes unwritten/reserved bytes visible in hex assertions.
