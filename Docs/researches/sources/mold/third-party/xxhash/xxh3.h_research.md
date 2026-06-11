# Research: sources/mold/third-party/xxhash/xxh3.h

Source group: `group-007426-fc6d15f0bac5`
Grouped report: `Docs/researches/groups/group-007426-fc6d15f0bac5_research.md`

## `sources/mold/third-party/xxhash/xxh3.h`
Purpose: compatibility shim for legacy code that still includes `xxh3.h` directly.

Important symbols/configuration:
- Defines `XXH_INLINE_ALL` before including `xxhash.h`, reproducing the old “header-only source inclusion” effect.
- Comments explicitly deprecate direct use and state `xxhash.h` is the supported interface.

Dependencies:
- Sole dependency is `xxhash.h`.

Integration role:
- Preserves source compatibility for downstream code written against earlier xxHash layouts without keeping a separate XXH3 implementation file.

Risks:
- Because it forces `XXH_INLINE_ALL`, inclusion can materially change code generation, binary size, and ODR behavior compared with plain `xxhash.h`.
- The comments warn future versions may emit warnings/errors or remove this file entirely; it is a transitional interface.

Study notes:
- There is no executable logic here; the file’s significance is build-time behavior and include compatibility.
