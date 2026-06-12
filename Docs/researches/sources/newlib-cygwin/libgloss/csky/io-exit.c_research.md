# Research: sources/newlib-cygwin/libgloss/csky/io-exit.c

## Purpose
Provides csky libgloss runtime support for implements `__attribute__`. The file is 29 lines and belongs to the `csky` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__attribute__`.
- Included interfaces: `"io.h"`.

## Control flow
- When `HOSTED` is enabled, the wrapper fills a four-word `gdb_parambuf_t`, calls `__hosted(function, parameters)`, translates returned errno, and returns the host result; otherwise it usually fails with `ENOSYS`.

## Dependencies
- Direct includes are `"io.h"`.
- Referenced syscall/host operation constants include `HOSTED_EXIT`.
- Runtime/link dependencies: board-provided `__hosted` / `__io_hosted` bridge.

## Integration points
- Integrated as a csky support object alongside startup and syscall objects in the libgloss BSP library.
- The hosted path is compile-time gated by `HOSTED`, so the same source can either talk to GDB remote file I/O or return unsupported-operation errors.

## Risks
- Hosted and unhosted builds diverge at preprocessor time; missing `HOSTED` coverage can leave libc calls returning `ENOSYS`.

## Test/build signals
- Build both hosted and unhosted variants where possible to confirm the GDB file-I/O path and the `ENOSYS` fallback.

## File-Specific Notes
- The file mentions operation constants `HOSTED_EXIT`.
- Notable implementation tokens are `__hosted`, `HOSTED_`.
- Source comments identify the component as: #if HOSTED __hosted (HOSTED_EXIT, (void *)code);
