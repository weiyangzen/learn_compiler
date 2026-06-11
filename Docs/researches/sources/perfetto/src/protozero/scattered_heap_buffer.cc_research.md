# Research: sources/perfetto/src/protozero/scattered_heap_buffer.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/scattered_heap_buffer.cc`
Purpose: heap-backed chunk provider for scattered proto writing, with slice reuse and stitching utilities. Important symbols: `Slice`, `GetNewBuffer`, `GetSlices`, `StitchSlices`, `StitchAsUniquePtr`, `GetRanges`, `AdjustUsedSizeOfCurrentSlice`, and `Reset` with `cached_slice_` reuse. Integration/risk notes: slice bookkeeping depends on `writer_->bytes_available()` being current when querying slices, and growth doubles slice size up to `maximum_slice_size_`; reset optimizes reuse of the first slice rather than freeing everything.
