# Research: sources/mold/third-party/tbb/src/tbb/dynamic_link.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/dynamic_link.h`
- Purpose: public internal interface for dynamic symbol resolution.
- Important symbols: `pointer_to_handler`, `dynamic_link_descriptor`, `dynamic_link_handle`, `DLD`/`DLD_NOWEAK`, `DYNAMIC_LINK_*` flags, `dynamic_link_error_t`.
- API contract: resolves the first `required` descriptors atomically from caller perspective; descriptor handlers are only committed if all required symbols are found.
- Dependencies: `_config.h`, `<atomic>`, `<mutex>`, and `<windows.h>` on Windows.
- Integration role: shared descriptor format for all optional-runtime binding tables throughout the TBB sources.
- Risks: documented limit of 20 required descriptors is enforced in implementation, not type system; weak-symbol support changes descriptor layout at compile time.
