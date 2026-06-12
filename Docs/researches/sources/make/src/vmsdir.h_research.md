# Research: sources/make/src/vmsdir.h

## Purpose

`vmsdir.h` provides a dirent-like compatibility interface for older OpenVMS environments that do not supply a suitable directory API.

## Important APIs and Data Structures

- `MAXNAMLEN` is set to 255.
- `struct direct` stores offset, file id, record length, name length, and `d_name`.
- `DIRSIZ(dp)` computes an aligned record size for a `struct direct`.
- `d_ino` aliases `d_fileno` for compatibility.
- `typedef struct DIR` embeds a reusable `struct direct`, a result buffer, and an RMS FAB.
- Prototypes declare `opendir()`, `readdir()`, `closedir()`, and `vmsify()`.

## Control Flow

This header has no runtime control flow. It supplies structures and prototypes consumed by `vmsfunctions.c`, where RMS parse/search calls fill the `DIR` and `direct` records.

## Dependencies

The header depends on `<rms.h>` and VMS compiler/platform macros such as `__DECC`, `__GNUC__`, `__ALPHA`, and FAB type variants.

## Integration Points

`vmsfunctions.c` implements the declared directory functions under `HAVE_VMSDIR_H`. Other make directory scanning code can use this compatibility layer as if it were a POSIX-like `dirent` API.

## Risks

The structure layout follows old VMS/RMS expectations and fixed name lengths. Prototype declarations are K&R-style for some functions, which can hide type mismatches on modern compilers. Case handling and ODS5 long-name behavior are not represented in this header alone.

## Test and Build Signals

Signals include VMS builds on older and newer compilers, directory scans returning expected filenames, correct cleanup of RMS buffers in the implementation, and compatibility with make's generic directory cache code.
