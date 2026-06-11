# Research: sources/mold/third-party/zlib/zlib.h

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/zlib.h`
- Purpose: Public API header for zlib 1.3.1, defining the compression/decompression contract, public structs, constants, function declarations, and macro wrappers.
- Important symbols/configuration: `z_stream`, `gz_header`, `gzFile`, all `Z_*` status/flush/strategy constants, public APIs for deflate/inflate/gz/checksum operations, init macros (`deflateInit`, `inflateInit`, etc.) that expand to underscore-suffixed ABI functions with version/size checks, and large-file aliasing for `gzopen/gzseek/gztell/gzoffset`. It also exposes the minimal `struct gzFile_s` needed for the `gzgetc` macro.
- Dependencies/integration: Includes `zconf.h` and is the canonical consumer-facing header. It defines both the documented public surface and a handful of “undocumented functions” that are still exported.
- Risks: Because many apparent functions are macros, call sites can behave differently in contexts like function pointers or foreign bindings. The exposed partial `gzFile_s` layout exists solely for `gzgetc` and is intentionally not a stable general-purpose struct contract.
- Study notes: The long comments are effectively the API specification. Pair them with `zconf.h.in` for ABI questions and with `uncompr.c`/`example.c` for concrete usage patterns.
