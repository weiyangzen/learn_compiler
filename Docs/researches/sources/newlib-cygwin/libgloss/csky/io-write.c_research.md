# Research: sources/newlib-cygwin/libgloss/csky/io-write.c

## Purpose
Provides csky libgloss runtime support for writes bytes to a host-side file descriptor. The file is 48 lines and belongs to the `csky` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `write`.
- Included interfaces: `<unistd.h>`, `<errno.h>`, `"io.h"`.
- Important macros/constants: `IO`.

## Control flow
- When `HOSTED` is enabled, the wrapper fills a four-word `gdb_parambuf_t`, calls `__hosted(function, parameters)`, translates returned errno, and returns the host result; otherwise it usually fails with `ENOSYS`.

## Dependencies
- Direct includes are `<unistd.h>`, `<errno.h>`, `"io.h"`.
- Referenced syscall/host operation constants include `HOSTED_WRITE`.
- Runtime/link dependencies: global `errno` and newlib error reporting, board-provided `__hosted` / `__io_hosted` bridge.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.
- The hosted path is compile-time gated by `HOSTED`, so the same source can either talk to GDB remote file I/O or return unsupported-operation errors.

## Risks
- Hosted and unhosted builds diverge at preprocessor time; missing `HOSTED` coverage can leave libc calls returning `ENOSYS`.
- Pointer values are packed into 32-bit protocol fields, so ABI width assumptions matter for hosted I/O correctness.
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.

## Test/build signals
- Smoke tests should link a minimal newlib program that exercises stdio or direct file-descriptor I/O under the architecture simulator/hosted debugger.
- Build both hosted and unhosted variants where possible to confirm the GDB file-I/O path and the `ENOSYS` fallback.

## File-Specific Notes
- The file mentions operation constants `HOSTED_WRITE`.
- Notable implementation tokens are `__hosted`, `errno`, `ENOSYS`, `HOSTED_`.
- Source comments identify the component as: #if HOSTED ret = __hosted (HOSTED_WRITE, parameters);
