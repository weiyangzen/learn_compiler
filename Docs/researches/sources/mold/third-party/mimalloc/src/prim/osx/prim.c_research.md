# Research: sources/mold/third-party/mimalloc/src/prim/osx/prim.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/osx/prim.c`
Purpose: macOS primitive backend selector.

- The file does not implement primitives directly; it includes `../unix/prim.c`.
- Integration role: macOS uses the generic Unix `mmap` backend for virtual memory primitives, while macOS-specific allocator override logic lives separately in `alloc-override-zone.c`.
- Dependency is purely textual inclusion, so macOS inherits all Unix primitive behavior plus Apple-specific preprocessor branches inside that file.
- Study note: platform behavior for macOS memory management should be researched in `prim/unix/prim.c`, not here.
