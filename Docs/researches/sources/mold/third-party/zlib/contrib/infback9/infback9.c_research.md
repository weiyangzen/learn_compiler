# Research: sources/mold/third-party/zlib/contrib/infback9/infback9.c

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/infback9/infback9.c`
- Implements `inflateBack9`, a callback-based decoder for PKWare deflate64 (“method 9”), using a 64 KiB window and explicit state machine.
- Important symbols/config: `inflateBack9Init_`, `inflateBack9`, `inflateBack9End`, `WSIZE 65536`, optional `MAKEFIXED` table generator, bit/input/output macros (`NEEDBITS`, `ROOM`, etc.), and main modes `TYPE`, `STORED`, `TABLE`, `LEN`, `DONE`, `BAD`.
- Dependencies/integration: uses `z_stream`/allocators from zlib, state definitions from `inflate9.h`, table builder from `inftree9.h`, and fixed tables from `inffix9.h`; API mirrors `inflateBack()` but without `windowBits`.
- Risks/study notes: unsupported contrib code by its own header comments; callback failure is surfaced as `Z_BUF_ERROR`, which conflates I/O refusal with buffer exhaustion; fixed-table include is compile-time embedded.
