# Research: sources/perfetto/src/protozero/message_unittest.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/message_unittest.cc`
Purpose: broad serialization test suite for `Message`, nested messages, handles, compaction, and scattered writes. Important coverage: primitive encoding, nested message sizes, `AppendScatteredBytes`, side-effect finalization of open children, deep recursion stress, `MessageHandle` finalization/move semantics, and compact vs non-compact size-field backpatching. Risks/study notes: hash-based deep tests are good regression sentinels but opaque for debugging; several tests rely on internal size-field layout and chunk geometry, so refactors to packing/finalization are likely to break them.
