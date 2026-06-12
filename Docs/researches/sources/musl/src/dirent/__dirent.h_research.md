# Research: sources/musl/src/dirent/__dirent.h

## Purpose
Defines musl's private `DIR` stream layout used by the directory traversal functions in this folder.

## Important APIs/Data Structures
This header exposes macros, declarations, and shared structures used by sibling sources. Visible macros include none visible in this file; visible declarations include `tell`, `fd`, `buf_pos`, `buf_end`, `lock`, `buf`. The file has 12 source lines, so its build footprint is small within this subset.

## Control Flow
There is no standalone runtime control flow; the header contributes compile-time tables, macros, types, or declarations. Consumers include it and execute the table lookups or helper macros in their own control paths. Visible dependency hooks include none visible in this file.

## Dependencies
Direct includes: none visible in this file.

## Integration Points
Integrates through compile-time inclusion or object-file linkage in musl's libc build. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Directory stream code is sensitive to `d_reclen`, buffer offsets, `errno` preservation, and concurrent access through locks.

## Test/Build Signals
Run directory traversal tests covering empty directories, long names, sorting, telldir/seekdir, fd ownership, close behavior, and errno preservation. Header changes should be validated by compiling every listed consumer that includes it directly or indirectly.
