# Research: sources/mold/third-party/zstd/zlibWrapper/examples/minigzip.c

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/examples/minigzip.c`
Purpose: wrapper-adapted `minigzip` example, exercising gzip-like file compression/decompression APIs through `zstd_zlibwrapper.h`.

Important symbols/configuration:
- CLI behavior: supports `-c`, `-d`, `-f`, `-h`, `-r`, `-1..-9`.
- Platform handling: binary mode macros, Windows CE error translation, suffix handling (`GZ_SUFFIX`), optional `USE_MMAP`.
- Buffered file helpers: `gz_compress()`, `gz_uncompress()`, `file_compress()`, `file_uncompress()`.
- `Z_SOLO` path defines simplified local `gz*` implementations atop `deflate/inflate`.

Dependencies:
- Wrapper header instead of `zlib.h`.
- Standard C/POSIX file APIs; optional mmap/syscalls on supported platforms.

Integration role:
- End-to-end wrapper demonstration for gzip-style workflows, both pipe mode and file mode.
- Likely paired with the Makefile’s `minigzip`/`minigzip_zstd` targets to compare zlib-backed and zstd-backed wrapper behavior.

Risks:
- It preserves zlib-oriented CLI semantics even if the backend compression format/behavior differs under wrapper configuration.
- Error handling remains intentionally lightweight; file replacement via `unlink()` is destructive.
- The `Z_SOLO` compatibility implementation is minimal and may not match full gz semantics beyond this sample’s needs.

Study notes:
- This file is more about wrapper surface compatibility than about zstd internals.
- The broad platform conditionals and local `gz*` fallbacks make it a useful map of the wrapper’s portability expectations.
