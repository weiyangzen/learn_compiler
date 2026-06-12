# Research: sources/newlib-cygwin/libgloss/unlink.c

## Purpose

This common libgloss stub implements `unlink` for bare-metal targets with no filesystem by returning an I/O error.

## Important APIs/Data Structures

- Public entry point: `unlink(const char *path)`.
- Uses `errno = EIO` and returns `-1`.
- Includes `glue.h` for the target libgloss support declarations.

## Control Flow

`unlink` ignores the path, sets `errno`, and fails immediately. There is no host call, device call, or path parsing.

## Dependencies

The file depends only on `<errno.h>` and `glue.h` and is suitable for simple board libraries that provide no filesystem backend.

## Integration Points

Targets can include this object to satisfy newlib's low-level remove operation when only console I/O is available.

## Risks

Callers cannot distinguish nonexistent files from unsupported filesystems because all failures collapse to `EIO`. If a target later gains host file I/O, this stub must be replaced.

## Test/Build Signals

A link test confirms `_unlink`/`unlink` resolution depending on the selected namespace. Runtime behavior is a simple assertion that `unlink(any)` returns `-1` and sets `errno` to `EIO`.
