# Research: sources/mold/third-party/zlib/contrib/infback9/inflate9.h

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/infback9/inflate9.h`
- Internal state definition for the deflate64 inflater.
- Important symbols/config: `inflate_mode` enum and `struct inflate_state` with `window`, code-length scratch arrays, work area, and `code codes[ENOUGH]`.
- Dependencies/integration: shared by `infback9.c` and `inftree9.c`; `ENOUGH` comes from `inftree9.h`.
- Risks/study notes: marked internal-only; table sizing and state layout are tightly coupled to the table builder’s assumptions.
