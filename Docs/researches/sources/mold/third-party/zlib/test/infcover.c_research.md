# Research: sources/mold/third-party/zlib/test/infcover.c

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/test/infcover.c`
- Purpose: Coverage-oriented inflate test harness that deliberately drives rare branches and error paths in `inflate.c`, `infback.c`, `inffast.c`, and `inftrees.c`.
- Important symbols/configuration: Custom memory tracker (`mem_setup`, `mem_limit`, `mem_done`), hex decoder `h2b`, generic runner `inf`, and focused suites `cover_support`, `cover_wrap`, `cover_back`, `cover_inflate`, `cover_trees`, `cover_fast`. It defines `ZLIB_INTERNAL` and includes `inftrees.h` and `inflate.h`, then directly manipulates `struct inflate_state`.
- Dependencies/integration: This is tightly coupled to zlib internals, not just public headers. It exists to validate internal state machines and memory-failure handling, including direct calls to `inflate_table()` and forced state mutations.
- Risks: Highly brittle by design; it depends on private struct layout and even overwrites `state->mode` to manufacture impossible states. Any internal refactor can break the test without changing public behavior.
- Study notes: Useful for mapping inflate error codes/messages to exact parser states. Follow `inf()` and `try()` to see how the test injects malformed streams, dictionary paths, and allocation failures.
