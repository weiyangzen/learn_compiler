# Research: sources/sysprof/src/libsysprof/sysprof-leak-detector.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-leak-detector.c`
- Purpose: detects leaked allocations by replaying allocation/free frames and retaining unmatched positive allocations in an RB tree keyed by address.
- Key symbols: `SysprofAllocNode`, `SysprofAllocs`, `RB_GENERATE_STATIC`; positive `size` inserts, non-positive `size` removes matching address; remaining nodes become leak positions in the output bitset.
- Dependencies/integration: uses document allocation/frame internals, `EggBitset`, capture frame array access, and BSD-style `tree.h` RB-tree macros.
- Risks/study notes: likely logic bug in frame reuse loop: after advancing `pos`, it updates `frame->frame` using the previously computed `ptr`, so subsequent iterations can read stale frame data; cleanup helper `sysprof_alloc_node_free()` only frees immediate children recursively by pointer capture, not a full tree walk, so it is not a robust tree destructor.
