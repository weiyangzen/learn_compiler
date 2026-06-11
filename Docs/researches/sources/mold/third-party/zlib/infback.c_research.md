# Research: sources/mold/third-party/zlib/infback.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/infback.c`
Purpose: alternate inflate implementation using caller-supplied input/output callbacks instead of `next_in`/`next_out` buffer management. Important symbols are `inflateBackInit_()`, `inflateBack()`, `inflateBackEnd()`, the local `fixedtables()` helper, and the macro set `PULL`, `PULLBYTE`, `NEEDBITS`, `ROOM`, `LOAD`, `RESTORE`, `INITBITS` that encode the state machine mechanics. Dependencies are `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`; main risks are callback contract strictness, manual bit-buffer/state handling, and divergence risk since this file is largely a fork of logic from `inflate.c`.
