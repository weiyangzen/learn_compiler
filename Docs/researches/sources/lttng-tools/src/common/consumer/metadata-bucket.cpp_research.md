# Research: sources/lttng-tools/src/common/consumer/metadata-bucket.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/metadata-bucket.cpp`
- Implements an aggregation buffer for metadata subbuffers so incoherent metadata fragments can be combined and flushed only at coherence boundaries.
- Important symbols:
  - `metadata_bucket` stores dynamic `content`, flush callback/data, and `buffer_count`.
  - `metadata_bucket_fill()` appends padded metadata fragments until `buffer->info.metadata.coherent` is true, then synthesizes a combined `stream_subbuffer` and invokes the flush callback.
  - `metadata_bucket_reset()` clears the dynamic buffer and count.
- Dependencies: `stream_subbuffer` metadata layout from `consumer.hpp`, dynamic-buffer helpers, buffer views, logging/macros.
- Integration role:
  - Sits between metadata extraction and output so downstream code can treat grouped metadata as one logical flush unit.
  - Preserves padding rules: intermediate padded subbuffers are accumulated, but padding of the final coherent buffer is trimmed from `subbuf_size`.
- Risks:
  - Assumes `coherent` optional is set and meaningful; code uses `LTTNG_OPTIONAL_GET`.
  - Bucket destruction with remaining content only warns; caller must ensure eventual flush/reset.
  - Padding math is subtle and protocol-facing.
- Study notes:
  - The “virtual subbuffer” idea is the core concept here.
  - Direct-flush fast path avoids copying when a coherent buffer arrives into an empty bucket.
