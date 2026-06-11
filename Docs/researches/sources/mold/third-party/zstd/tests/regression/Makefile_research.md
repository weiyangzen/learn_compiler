# Research: sources/mold/third-party/zstd/tests/regression/Makefile

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/regression/Makefile`
- Purpose: build recipe for the `tests/regression` harness and its local helper objects.
- Important symbols/configuration: uses `curl-config` for flags/libs, sets `PROGDIR`, `LIBDIR`, `ZSTD_CPPFLAGS`; builds `xxhash.o`, `util.o`, `data.o`, `config.o`, `method.o`, `result.o`, `test.o`; target `libzstd.a` invokes `make -C ../../lib libzstd.a-mt` then copies the archive locally.
- Dependencies/integration: couples regression tests to the in-tree zstd library, programs utilities, and libcurl; output binary is `test`.
- Risks/study notes: build portability depends on `curl-config` and the presence of `libzstd.a-mt` in the lib makefiles. Local copying of `libzstd.a` means stale artifacts are possible if clean rules are skipped.
