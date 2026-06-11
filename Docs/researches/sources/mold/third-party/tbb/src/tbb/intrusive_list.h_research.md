# Research: sources/mold/third-party/tbb/src/tbb/intrusive_list.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/intrusive_list.h`
- Purpose: generic non-owning intrusive doubly linked list utilities.
- Important symbols: `intrusive_list_base`, iterator implementation, `memptr_intrusive_list`, `intrusive_list`.
- Dependencies: `oneapi/tbb/detail/_intrusive_list_node.h`.
- Integration role: reusable internal container for scheduler structures that want zero-allocation list membership.
- Behavior: list uses a sentinel head node and tracks `my_size`; iterators are bidirectional wrappers over raw node pointers.
- Risks: not thread-safe; `memptr_intrusive_list::item()` uses pointer arithmetic through a fabricated address, so it is ABI/layout-sensitive and assumes standard member placement behavior.
