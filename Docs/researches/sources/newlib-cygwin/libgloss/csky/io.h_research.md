# Research: sources/newlib-cygwin/libgloss/csky/io.h

## Purpose
Defines the C-SKY hosted-I/O protocol shared by the syscall wrappers: GDB file-I/O function ids, fixed parameter buffers, protocol stat/time structures, errno mappings, and warning helpers. The file is 154 lines and belongs to the `csky` libgloss area.

## Important APIs/data structures
- Included interfaces: `<stdint.h>`, `<sys/types.h>`, `<sys/time.h>`, `<sys/stat.h>`.
- Important macros/constants: `HOSTED_EXIT`, `HOSTED_INIT_SIM`, `HOSTED_OPEN`, `HOSTED_CLOSE`, `HOSTED_READ`, `HOSTED_WRITE`, `HOSTED_LSEEK`, `HOSTED_RENAME`, `HOSTED_UNLINK`, `HOSTED_STAT`, `HOSTED_FSTAT`, `HOSTED_GETTIMEOFDAY`, `HOSTED_ISATTY`, `HOSTED_SYSTEM`, `GDB_O_RDONLY`, `GDB_O_WRONLY`, `GDB_O_RDWR`, `GDB_O_APPEND`, ... .
- Important data structures: `struct gdb_stat`, `struct gdb_timeval`, `struct stat`, `struct timeval`.

## Control flow
- When `HOSTED` is enabled, the wrapper fills a four-word `gdb_parambuf_t`, calls `__hosted(function, parameters)`, translates returned errno, and returns the host result; otherwise it usually fails with `ENOSYS`.

## Dependencies
- Direct includes are `<stdint.h>`, `<sys/types.h>`, `<sys/time.h>`, `<sys/stat.h>`.
- Referenced syscall/host operation constants include `HOSTED_EXIT`, `HOSTED_INIT_SIM`, `HOSTED_OPEN`, `HOSTED_CLOSE`, `HOSTED_READ`, `HOSTED_WRITE`, `HOSTED_LSEEK`, `HOSTED_RENAME`, `HOSTED_UNLINK`, `HOSTED_STAT`, `HOSTED_FSTAT`, `HOSTED_GETTIMEOFDAY`, `HOSTED_ISATTY`, `HOSTED_SYSTEM`.
- Runtime/link dependencies: global `errno` and newlib error reporting, board-provided `__hosted` / `__io_hosted` bridge.

## Integration points
- Integrated as a shared header contract for sibling wrappers and generated stubs in the same architecture directory.
- The hosted path is compile-time gated by `HOSTED`, so the same source can either talk to GDB remote file I/O or return unsupported-operation errors.

## Risks
- Hosted and unhosted builds diverge at preprocessor time; missing `HOSTED` coverage can leave libc calls returning `ENOSYS`.
- Pointer values are packed into 32-bit protocol fields, so ABI width assumptions matter for hosted I/O correctness.
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.

## Test/build signals
- Build both hosted and unhosted variants where possible to confirm the GDB file-I/O path and the `ENOSYS` fallback.

## File-Specific Notes
- The file mentions operation constants `HOSTED_EXIT`, `HOSTED_INIT_SIM`, `HOSTED_OPEN`, `HOSTED_CLOSE`, `HOSTED_READ`, `HOSTED_WRITE`, `HOSTED_LSEEK`, `HOSTED_RENAME`, `HOSTED_UNLINK`, `HOSTED_STAT`, `HOSTED_FSTAT`, `HOSTED_GETTIMEOFDAY`.
- Notable implementation tokens are `__hosted`, `errno`, `EINVAL`, `HOSTED_`.
- Source comments identify the component as: hosted & unhosted io support. #if HOSTED
