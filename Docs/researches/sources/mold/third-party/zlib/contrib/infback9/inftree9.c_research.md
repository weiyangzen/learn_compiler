# Research: sources/mold/third-party/zlib/contrib/infback9/inftree9.c

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/infback9/inftree9.c`
- Builds canonical Huffman decode tables for deflate64 decoding.
- Important symbols/config: exported `inflate_table9()`, `MAXBITS 15`, `inflate9_copyright`, local base/extra tables for lengths and distances, and workspace arrays `count`/`offs`.
- Dependencies/integration: uses `code`/`codetype` definitions from `inftree9.h` and is called by `infback9.c` for dynamic/fixed table construction.
- Risks/study notes: returns `-1` for invalid or incomplete code sets in several cases and `1` when table space is insufficient; `ENOUGH_*` constants in the header are critical ABI/configuration assumptions.
