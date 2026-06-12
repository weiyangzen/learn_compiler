# Research: sources/nasm/nasmlib/file.c

## Purpose
Centralizes portable file opening, binary-mode handling, existence checks, file size, and modification time queries for NASM.

## Important APIs/Data Structures
Exports `nasm_set_binary_mode`, `nasm_open_read`, `nasm_open_write`, `nasm_file_exists`, `nasm_file_size`, `nasm_file_size_by_path`, and `nasm_file_time`. It abstracts OS filename/stat types with `os_filename` and `os_struct_stat`.

## Control Flow
On Windows, paths are converted to wide strings and `_wfopen`/wide stat APIs are used. On other platforms, direct `fopen`, `access`/`faccessat`, and `stat`/`fstat` are used when available. Fatal flags convert open failures into NASM fatal errors.

## Dependencies
Depends on configure feature macros, `compiler.h`, `nasmlib.h`, `error.h`, and platform headers for stat/access/binary mode APIs.

## Integration Points
Used by assembler input/output paths, preprocess include handling, file mapping, and dependency checks. It mediates text/binary behavior for cross-platform builds.

## Risks
Feature-macro fallbacks can silently disable stat or fstat behavior. Windows conversion uses `CP_ACP`, so filenames outside the active code page can fail.

## Test/Build Signals
Tests should cover text/binary open, fatal/nonfatal missing files, directory-vs-regular checks, size by stream/path, and Windows long-path behavior where available.
