# Research: sources/perfetto/include/perfetto/ext/base/intrusive_list.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/intrusive_list.h`
Purpose: intrusive doubly linked list container with no per-node allocation. Important symbols: `internal::ListNode`, `internal::ListOps`, `IntrusiveListNode`, `IntrusiveList<T, ListTraits>`, and its single-pass `Iterator`; traits must provide `node_offset()`. Dependencies/integration: relies on `offsetof`-style layout knowledge and `PERFETTO_DCHECK` for defensive checks. Risks/study: correctness depends on stable object layout and caller discipline; nodes are embedded in elements, so lifetime/removal mistakes can corrupt the list.
