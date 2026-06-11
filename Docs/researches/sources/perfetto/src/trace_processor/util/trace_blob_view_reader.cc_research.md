# Research: sources/perfetto/src/trace_processor/util/trace_blob_view_reader.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/trace_blob_view_reader.cc`
Purpose: buffered reader for slicing logical byte ranges across a queue of `TraceBlobView` chunks.

Important symbols/configuration: `PushBack` appends chunks with absolute offsets; `PopFrontUntil` discards or trims front entries up to a target file offset. `SliceOffImpl` implements both single-slice copying and multi-slice non-copying via a visitor, with a fast path for slices contained entirely in the first chunk. `SliceOff` returns an owning stitched `TraceBlobView` if needed; `MultiSliceOff` returns chunk views.

Dependencies/integration: depends on `TraceBlob`, `TraceBlobView`, `upper_bound`, and is used by parsers needing cross-chunk reads without flattening everything eagerly.

Risks/study notes: requesting unavailable data returns empty/`nullopt` rather than partial slices. Cross-chunk `SliceOff` allocates and copies, so callers sensitive to copying should prefer `MultiSliceOff` or iterator APIs.
