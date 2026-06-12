# Research: sources/make/src/w32/subproc/proc.h

## Purpose

`w32/subproc/proc.h` declares small internal types and helpers for the Windows subprocess implementation.

## Important APIs and Data Structures

- `typedef int bool_t;` is the local boolean type used by subprocess helpers.
- Error constants `E_SCALL`, `E_IO`, `E_NO_MEM`, and `E_FORK` classify subprocess failures.
- `arr2envblk(char **arr, char **envblk_out, size_t *envsize_needed)` converts an environment vector into a Windows environment block.

## Control Flow

The header has no runtime control flow. It defines constants and the internal environment-conversion prototype implemented in `misc.c`.

## Dependencies

The `arr2envblk()` declaration uses `size_t`, so including translation units must include a size definition before or alongside this header. It is used with Windows subprocess code.

## Integration Points

`misc.c` implements the declared helper. Process creation code in the same subsystem uses the error constants and environment block conversion before invoking Windows APIs.

## Risks

The boolean and error constants are local conventions rather than standard errno values, so callers must map them deliberately. Missing `size_t` includes can cause compile issues. Environment block ownership is not expressed in the prototype.

## Test and Build Signals

Signals include successful compilation of all Windows subprocess files, tests for environment block conversion, and process creation failure paths that use the declared error categories.
