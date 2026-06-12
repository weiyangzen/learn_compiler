# Research: sources/nasm/nasmlib/path.c

## Purpose
Implements host-specific path manipulation for basename, dirname, joining, and extension replacement across Unix, DOS/Windows, classic Mac, VMS, and unknown path styles.

## Important APIs/Data Structures
Exports `nasm_basename`, `nasm_dirname`, `nasm_catfile`, and `filename_set_extension`. Path behavior is controlled by `PATHSTYLE` and macros such as `separators`, `cleandirend`, `catsep`, `curdir`, and `extsep`.

## Control Flow
The file selects path syntax at compile time, finds filename boundaries by scanning for separators, trims directory endings where appropriate, joins directory/file with optional separator insertion, and replaces extensions by scanning backward within the basename.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, `error.h`, and NASM allocation helpers.

## Integration Points
Used by driver/output code to derive output names, include paths, and related generated filenames in a platform-aware way.

## Risks
`nasm_catfile` explicitly does not fully handle `file` containing directory components except on Unix-like syntax. Unknown path style degrades to minimal concatenation/duplication behavior.

## Test/Build Signals
Platform-specific tests should cover root paths, trailing separators, drive/volume syntax, extension stripping, empty extension, and relative path joining.
