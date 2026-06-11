# Research: sources/lttng-tools/src/common/consumer/metadata-bucket.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/metadata-bucket.hpp`
- Declares the opaque metadata bucket API used to accumulate and flush metadata subbuffers.
- Important symbols:
  - `metadata_bucket_flush_cb`
  - `metadata_bucket_status`
  - `metadata_bucket_create/destroy/fill/reset`
- Dependencies: `consumer.hpp` for `stream_subbuffer`.
- Integration role:
  - Thin interface boundary keeping bucket internals private while exposing a callback-driven flush model.
- Risks:
  - API leaves threading policy to caller; no internal synchronization.
  - Flush callback returning negative status is the only failure channel.
- Study notes:
  - Minimal header; behavior is entirely defined by `metadata_bucket_fill()` in the `.cpp`.
