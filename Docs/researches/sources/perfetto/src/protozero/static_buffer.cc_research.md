# Research: sources/perfetto/src/protozero/static_buffer.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/static_buffer.cc`
Purpose: delegate for one-shot fixed-capacity writing.

- Important symbols: `StaticBufferDelegate::~StaticBufferDelegate`, `StaticBufferDelegate::GetNewBuffer`.
- Dependencies: `perfetto/protozero/static_buffer.h`, `perfetto/base/logging.h`.
- Integration role: feeds a single preallocated `ContiguousMemoryRange` to stream writers; intended for callers that already know the upper bound.
- Risks: second growth attempt is fatal via `PERFETTO_FATAL("Static buffer too small")`; estimate mistakes become process-terminating, not recoverable errors.
- Study notes: internal `get_new_buffer_called_once_` is the only enforcement visible here.
