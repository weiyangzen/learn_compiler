# Research: sources/mold/third-party/zlib/contrib/minizip/Makefile.am

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/Makefile.am`
- Purpose: Automake/libtool build definition for the Minizip library, optional demos, headers, and pkg-config metadata.
- Important symbols/config: `libminizip_la_SOURCES`, `libminizip_la_LDFLAGS = ... -version-info 1:0:0 -lz`, conditional `WIN32` inclusion of `iowin32.c/h`, and `COND_DEMOS` gating `miniunzip`/`minizip`.
- Dependencies/config: consumes zlib source/build dirs via `AM_CPPFLAGS` and `AM_LDFLAGS`; installs public headers under `$(includedir)/minizip`.
- Integration role: authoritative packaging/build description for creating `libminizip.la` and the installed development surface.
- Risks: library ABI versioning is fixed here; demo binary name is `miniunzip` while the plain Makefile uses `miniunz`, so packaging/build paths differ slightly.
- Study notes: this file shows the intended public API set: `crypt.h`, `ioapi.h`, `mztools.h`, `unzip.h`, `zip.h`, plus optional Windows I/O helpers.
