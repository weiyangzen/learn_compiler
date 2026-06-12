# Research: sources/newlib-cygwin/winsup/cygwin/kernel32.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/kernel32.cc` reimplements selected Win32 Kernel32 object and path APIs so Cygwin applications use the Cygwin shared-object namespace and Cygwin path semantics.

## Important APIs/Data Structures

wide/ANSI wrappers for `CreateEvent`, `OpenEvent`, `CreateMutex`, `OpenMutex`, `CreateSemaphore`, `OpenSemaphore`, `CreateFileMapping`, `OpenFileMapping`, path helpers such as `GetFileAttributes`, `GetFileAttributesEx`, `FindFirstFile`, `FindNextFile`, and internal use of NT object calls, `get_shared_parent_dir`, `sys_mbstowcs`, `SetLastError`, path conversion, and fhandler/dtable state.

## Control Flow

Each ANSI wrapper converts names to UTF-16 and calls the wide version. Object-creation wrappers build `UNICODE_STRING` and `OBJECT_ATTRIBUTES` rooted in `get_shared_parent_dir`, call the corresponding NT create/open routine, and translate `NTSTATUS` into `LastError`. File/path wrappers convert Cygwin paths to Windows paths or fhandlers before invoking the underlying Win32/NT query.

## Dependencies

Direct dependencies are `winsup.h`, `shared_info.h`, `ntdll.h`, `cygerrno.h`, `security.h`, `path.h`, `fhandler.h`, `dtable.h`, `cygheap.h`, `tls_pbuf.h`, `winf.h`, and `sys/cygwin.h`, plus NT object manager and Win32 Kernel32 types.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Namespace mistakes would let Cygwin processes disagree about named events, mutexes, semaphores, or mappings. Incorrect ANSI/Wide conversion or LastError mapping can break Win32 callers, while path wrapper changes can affect both Cygwin and native Windows file semantics.

## Test/Build Signals

Build signals are successful C++ compilation against NT, security, path, fhandler, dtable, and cygheap internals. Runtime signals include named object sharing across Cygwin processes, correct `ERROR_ALREADY_EXISTS` behavior, ANSI/Wide name conversion tests, and file attribute/find wrappers matching Cygwin path expectations.
