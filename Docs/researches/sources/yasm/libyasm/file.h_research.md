# Research: sources/yasm/libyasm/file.h

## Purpose

`file.h` declares libyasm file, path, scanner, include-path, endian buffer-access, and fixed-size file-write helpers. It also chooses platform-specific path helper aliases through preprocessor checks.

## Important APIs/Data Structures

- `yasm_scanner` stores the re2c scanner buffer state.
- Scanner APIs: `yasm_scanner_initialize`, `yasm_scanner_delete`, and `yasm_fill_helper`.
- String/path APIs: `yasm_unescape_cstring`, UNIX/Windows split and combine helpers, `yasm__getcwd`, `yasm__abspath`, and `yasm__createpath_common`.
- Include APIs: `yasm_fopen_include`, `yasm_delete_include_paths`, `yasm_get_include_dir`, and `yasm_add_include_path`.
- Endian macros: `YASM_WRITE_*`, `YASM_SAVE_*`, `YASM_READ_*`, and `YASM_LOAD_*` handle little- and big-endian byte movement.
- Direct file writers expose 16- and 32-bit little/big-endian output helpers.

## Control Flow

Platform aliases map `yasm__splitpath`, `yasm__combpath`, and `yasm__createpath` to Windows or UNIX implementations at compile time. Buffer macros are expression/block macros intended to be used with `unsigned char *` buffers; the write/read forms increment pointers, while save/load forms do not.

Callers typically add include paths during setup, use `yasm_fopen_include()` during include resolution, and call `yasm_delete_include_paths()` during cleanup.

## Dependencies

The header requires `FILE`, `size_t`, and standard integer-compatible types to be available through the surrounding include environment. It uses `YASM_LIB_DECL` for export decoration and depends on implementation support in `file.c`.

## Integration Points

This header is included by numeric serialization, object output, parsers/scanners, preprocessors, and any code that needs portable path manipulation. The endian macros are especially important to object writers and to `intnum.c`/`floatnum.c` conversion helpers.

## Risks

- Macros evaluate pointer/value expressions directly and assume correct pointer type and sufficient buffer size.
- Shift operations inside macros depend on the destination variable's width and signedness; callers should pass unsigned-capable variables for 32-bit values.
- Platform aliasing is compile-time only, so cross-format path handling must call explicit UNIX/Windows helpers if needed.
- Include-path ownership is managed globally by the implementation, not by per-context objects.

## Test/Build Signals

Direct tests include split path, combined path, and unescaped string test programs in the libyasm tests directory. Build signals include successful compilation across platform macro combinations and no endian macro warnings under supported compilers.
