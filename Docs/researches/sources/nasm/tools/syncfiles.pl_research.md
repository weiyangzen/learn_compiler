# Research: sources/nasm/tools/syncfiles.pl

## Purpose
Perl utility that synchronizes generated file-list blocks from a source Makefile-like file into target files while adapting object suffixes, path separators, and continuations.

## Important APIs/Data Structures
CLI takes first file as template and following files as targets. Important routines/data are do_transform, %def_hints, %line_lists, %hints, and block markers #-- Begin name --# / #-- End name --#.

## Control Flow
Reads syntax hints from each file, records marked blocks from the first file with placeholders for object ending/path separator/continuation, then rewrites corresponding blocks in later files with transformed lines and an edit-in-source notice.

## Dependencies
Depends on Perl and consistent marker blocks in all participating files.

## Integration Points
Keeps generated build-file lists aligned across Makefile variants that use different syntax conventions.

## Risks
Mismatched or repeated markers cause hard failures. The target files are rewritten completely for synchronized blocks.

## Test/Build Signals
Signal is updated target files whose marked blocks match the source template after hint transformation.
