# Research: sources/mold/third-party/zlib/contrib/infback9/inffix9.h

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/infback9/inffix9.h`
- Generated fixed Huffman decode tables for deflate64 support.
- Important symbols/config: `static const code lenfix[512]` and `distfix[32]`, each entry carrying `{op,bits,val}` for decode-table use.
- Dependencies/integration: included directly inside `infback9.c`; depends on the `code` type from `inftree9.h`.
- Risks/study notes: implementation detail only, not public API; editing by hand would be error-prone since it is generated data rather than logic.
