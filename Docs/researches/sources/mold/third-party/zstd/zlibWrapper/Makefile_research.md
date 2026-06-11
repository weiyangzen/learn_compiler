# Research: sources/mold/third-party/zstd/zlibWrapper/Makefile

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/Makefile`
Purpose: builds and tests the zlib wrapper examples/bench tools against zlib and static `libzstd.a`, with optional wrapper-side zstd compression enabled via `MOREFLAGS=-DZWRAP_USE_ZSTD=1`.

Important symbols/configuration:
- Library/path knobs: `ZLIB_LIBRARY`, `ZLIB_PATH`, `ZSTDLIBDIR`, `ZSTDLIBRARY`, `ZLIBWRAPPER_PATH`.
- Shared object lists: `GZFILES`, `EXAMPLE_PATH`, `PROGRAMS_PATH`, `TEST_FILE`.
- Include flags add zlib wrapper headers plus zstd common/program sources; `XXH_NAMESPACE=ZSTD_` avoids symbol clashes.
- Strict compile defaults: C89 mode, pedantic warnings, explicit `NO_snprintf`/`NO_vsnprintf`.
- `release` target strips strict/debug flags; default build is `release`.
- Windows executable suffix handled by `EXT`.

Dependencies:
- Local zstd static library from `../lib`.
- System or provided zlib via `ZLIB_LIBRARY` / `ZLIB_PATH`.
- Example sources from `examples/` and support sources from `../programs` (`util.c`, `timefn.c`, `datagen.c`).

Integration role:
- Produces paired binaries with and without `ZWRAP_USE_ZSTD`: `example`, `example_zstd`, `fitblk`, `fitblk_zstd`, plus `minigzip`, `minigzip_zstd`, `zwrapbench`.
- `test` target exercises functional parity and basic wrapper behavior; `test-valgrind` adds memory checking.

Risks:
- `release` disables the strict flags entirely, so default local builds are less diagnostic than debug builds.
- Static linking to `libzstd.a` but dynamic/default linking to zlib can hide environment-specific issues.
- Tests assume executable names, local relative paths, and a Unix-like shell environment.

Study notes:
- `zstdTurnedOn_zlibwrapper.o` is the key variant mechanism: same source, different CPP define.
- The build graph shows wrapper examples are intended as compatibility smoke tests, not just demos.
