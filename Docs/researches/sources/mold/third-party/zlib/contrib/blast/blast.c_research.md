# Research: sources/mold/third-party/zlib/contrib/blast/blast.c

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/blast/blast.c`
- Implements a callback-driven decompressor for PKWare Data Compression Library streams (“explode” compatible), separate from standard deflate/gzip paths.
- Important symbols/config: `struct state` holds callback I/O, bit buffer, sliding window, and `jmp_buf`; core helpers are `bits()`, `decode()`, `construct()`, `decomp()`, and public `blast()`. Static Huffman tables are lazily built once using compact repeat-coded length tables.
- Dependencies/integration: depends only on `blast.h` and libc headers; uses caller-provided `blast_in`/`blast_out` functions, so it integrates as a small decompression engine rather than through zlib’s `z_stream`.
- Risks/study notes: `virgin` static table initialization is not thread-safe; error propagation mixes negative format errors and positive I/O-space errors, with input exhaustion implemented via `setjmp`/`longjmp`.
