# Research: sources/mold/third-party/zlib/test/minigzip.c

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/test/minigzip.c`
- Purpose: Minimal gzip-like CLI example for compressing/decompressing files or stdio streams using zlib.
- Important symbols/configuration: Platform conditionals for Windows/VMS/RISCOS/MSDOS, optional `USE_MMAP` fast path, `SET_BINARY_MODE`, `GZ_SUFFIX`, and command-line parsing for `-c`, `-d`, `-f`, `-h`, `-r`, and `-1..-9`. Under `Z_SOLO`, it supplies a simplified local `gzFile` implementation built on `deflateInit2`/`inflateInit2`.
- Dependencies/integration: Uses public `gz*` APIs in normal builds and serves as an example consumer/utility. The `Z_SOLO` block demonstrates how gzip file semantics can be layered on raw zlib streams.
- Risks: The file openly states error checking is limited. It unlinks originals after success, and the stdio path closes the passed streams inside `gz_compress`/`gz_uncompress`, which makes repeated `-c` multi-file use a sharp edge. The `Z_SOLO` shim is functionality-reduced versus real `gz*`.
- Study notes: Read this alongside `zlib.h` to see how mode strings map onto gzip strategy/level settings. The `Z_SOLO` branch is also a compact reference for wrapping streaming deflate/inflate around `FILE *`.
