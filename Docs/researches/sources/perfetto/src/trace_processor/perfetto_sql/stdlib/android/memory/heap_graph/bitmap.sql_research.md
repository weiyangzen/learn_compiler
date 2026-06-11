# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/bitmap.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/bitmap.sql`
Purpose: surfaces Java `android.graphics.Bitmap` heap objects with decoded `mId`/`mSourceId` metadata, sender resolution, and basic dimensions. Key symbols: `_android_bitmap_resolve_sender_upid`, `_android_bitmap_storage_type_name`, `heap_graph_bitmaps`; inputs include `heap_graph_object`, `heap_graph_class`, `heap_graph_object_data`, `heap_graph_primitive`, and `process`. Integration role: provides a high-value, domain-specific heap-graph table for bitmap leak and cross-process parcel analysis. Risks/study: decoding assumes current `Bitmap.cpp` encoding layout, scalar fields are NULL on proto heap graphs without primitive/object-data tables, and sender resolution depends on process lifetimes being captured.
