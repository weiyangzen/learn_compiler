# Research: sources/mold/third-party/zlib/contrib/untgz/Makefile

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/untgz/Makefile`
- Purpose: simple build script for the `untgz` utility against the local zlib static library.
- Important symbols/config: `CC=cc`, `CFLAGS=-g`, `untgz` target links `../../libz.a`, and `../../libz.a` is built by running top-level `./configure; make`.
- Dependencies: assumes a Unix-like shell, make, compiler, and a buildable zlib tree two directories up.
- Integration role: couples the contrib extractor to the in-tree zlib build rather than an installed system library.
- Risks: recursive `configure; make` inside a dependency is blunt and non-incremental; portability is limited.
- Study notes: this file documents include/link expectations for `untgz.c`: `-I../..` for headers and `-L../.. -lz` for the archive.
