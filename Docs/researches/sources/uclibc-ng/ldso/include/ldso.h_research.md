# Research: sources/uclibc-ng/ldso/include/ldso.h

## Purpose
Acts as the main common include for uClibc-ng dynamic-loader internals.

## Important APIs/Data Structures
Defines branch prediction helpers, mapping alignment macros, `struct init_fini_list`, `debug macros`, `loader global declarations (_dl_library_path`, `_dl_preload`, `_dl_progname`, `_dl_pagesize)`, `allocator/environment helpers`, `_dl_get_ready_to_run`, `and load_vdso`.

## Control Flow
The header configures low-level build context, includes syscall/string/ELF/TLS/hash headers when shared loading is available, sets debug/assert behavior differently for rtld versus non-rtld builds, then includes arch inline hooks and auxv declarations.

## Dependencies
Depends on many libc and ldso headers: `features.h`, `standard type headers`, `bits/fcntl.h`, `bits/wordsize.h`, `sys/types.h`, `bits/uClibc_page.h`, `sys/param.h`, `dl-syscall.h`, `dl-string.h`, `dl-elf.h`, `tls.h`, `dl-hash.h`, `optional dl-inlines.h`, `dl-defs.h`, `and dl-auxvt.h`.

## Integration Points
Included by architecture `elfinterp.c` files and generic loader sources. It centralizes visibility of loader globals, debug output, memory allocation, and startup handoff.

## Risks
Because nearly all ldso code includes this file, macro changes have large blast radius. Early rtld paths cannot depend on libc functions unless guarded. Debug/assert macros can terminate the process during startup.

## Test/Build Signals
Full dynamic-loader builds across target architectures are the primary signal. Runtime tests should cover normal startup, LD_DEBUG-enabled startup, secure mode, vDSO loading, and no-shared/no-ldso configurations.
