# Research: sources/mold/third-party/tbb/src/tbb/main.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/main.h`
- Purpose: declares the one-time initialization API and the `__TBB_InitOnce` helper type.
- Important symbols: `DoOneTimeInitialization`, `__TBB_InitOnce::{add_ref, remove_ref, lock, unlock, initialization_done}`.
- Dependencies: `governor.h`, `<atomic>`.
- Integration role: provides static-init and lazy-init machinery used by the runtime and ITT setup.
- Risks: comments explicitly rely on assumptions about library loading, destructor timing, and no new initialization after file-scope destruction begins.
