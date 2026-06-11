# Research: sources/perfetto/src/base/intrusive_list.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/intrusive_list.cc`
- Purpose: core list-node operations for an intrusive singly-fronted doubly-linked list implementation.
- Important symbols: `perfetto::base::internal::ListOps::{PushFront, PopFront, Erase}`.
- Dependencies: `IntrusiveListNode` layout from public header and Perfetto debug checks.
- Integration role: hidden backend for templated `IntrusiveList` container; manipulates embedded nodes without allocation.
- Risks: `Erase` does not clear removed node links, so reusing/erasing the same node twice would rely on higher-level discipline; `size_` correctness depends on callers not inserting the same node multiple times.
- Study notes: list tracks only `front_` and size, so no O(1) push-back/tail access is visible here.
