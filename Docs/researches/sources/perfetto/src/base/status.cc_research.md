# Research: sources/perfetto/src/base/status.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/status.cc`
- Purpose: error-status construction and payload management implementation.
- Important symbols: `ErrStatus`, `Status::{GetPayload, SetPayload, ErasePayload}`.
- Dependencies: standard string/variadic formatting utilities.
- Integration role: foundational error type used by newer APIs like regex and scheduler helpers.
- Risks: `ErrStatus` grows buffer heuristically to accommodate differing `vsnprintf` semantics; payload mutation is ignored on `OkStatus`, so callers must not assume lazy transition to error.
- Study notes: payloads are stored as a small vector-like `std::vector` of `{type_url, payload}` pairs and linearly searched.
