# Research: sources/systemtap/testsuite/systemtap.base/plt.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/plt.c`
- Large libc/PLT exercise fixture with multiple build modes (`LIBPLT1`, `LIBPLT2`, `NOLIBPLT`, `ONLY_MAIN`).
- Important symbols: wrappers like `xmalloc`, `savestring`, `open2/open3`, `basename2`, sorting/searching helpers over `muppets`, custom `printf` formatter registration, `datetime`, and top-level `zenme`.
- Integration role: rich target for PLT, shared-library, relocation, and external-library call tracing.
- Risks/study notes: lots of libc surface area is deliberate; CPP modes decide whether code lives in a library or executable.
