# Research: sources/mold/third-party/zlib/contrib/puff/puff.c

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/puff/puff.c`
- Purpose: compact, specification-oriented DEFLATE decoder intended as a readable/reference inflate, with optional size-scan mode when output is `NIL`.
- Important symbols: `struct state`, `bits()`, `stored()`, `decode()`, `construct()`, `codes()`, `fixed()`, `dynamic()`, and public `puff()`; compile-time switches include `SLOW` and `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR`.
- Dependencies/config: depends only on `setjmp.h` and `puff.h`; uses `setjmp`/`longjmp` for input underrun handling instead of pervasive error plumbing.
- Integration role: stands apart from zlib’s main inflate engine as a small-footprint/reference implementation and a test oracle for DEFLATE semantics.
- Risks: `fixed()` uses a static one-time table init with `virgin`, which is not thread-safe; scan mode can grow `outcnt` without bounds checks beyond `unsigned long`; error signaling is custom and must be interpreted by callers.
- Study notes: this file is rich in format commentary; `dynamic()` is the best place to study canonical Huffman construction and DEFLATE code-length RLE rules, while `codes()` captures the literal/length-distance execution model.
