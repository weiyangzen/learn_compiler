# Research: sources/valgrind/coregrind/m_debuglog.c

## Purpose

`m_debuglog.c` implements Valgrind's earliest available debug logging path and a small local `vprintf` formatter. It is deliberately self-contained because it is initialized before the rest of coregrind and is linked into both stage1 and stage2. Output is restricted to file descriptor 2 via direct platform syscalls, avoiding libc, heap allocation, and other Valgrind modules that may not be initialized yet.

## Important APIs/Data Structures

- `VG_(debugLog_setXml)(Bool xml)` toggles XML-aware string handling for `%ps`.
- `VG_(debugLog_vprintf)(send, send_arg2, format, vargs)` is the generic formatter used by debug logging and other early-printing code. It emits characters through a callback instead of allocating a formatted string.
- `VG_(debugLog_startup)(Int level, const HChar* who)` clamps the debug level to `[0, 10]`, stores it in the static `loglevel`, and emits a startup message.
- `VG_(debugLog_getLevel)(void)` returns the current static logging threshold.
- `VG_(debugLog)(Int level, const HChar* modulename, const HChar* format, ...)` emits a prefixed message only when `level <= loglevel`.
- `printf_buf` is a fixed 100-byte staging buffer used by `VG_(debugLog)`; `add_to_buf` flushes it before it gets close to full.
- Formatting flags are bitmasks: `VG_MSG_SIGNED`, `VG_MSG_ZJUSTIFY`, `VG_MSG_LJUSTIFY`, `VG_MSG_PAREN`, `VG_MSG_COMMA`, and `VG_MSG_ALTFORMAT`.

## Control Flow

At compile time, a platform-specific `local_sys_write_stderr` and `local_sys_getpid` are selected for Linux, Darwin, FreeBSD, Solaris, and supported architectures. The selected implementations issue raw syscalls in inline assembly; Solaris write handling retries on `EINTR`/`ERESTART`, while Darwin uses `_nocancel` write variants when available.

Generic helpers provide local string length, uppercase conversion, and `emit`, which writes non-empty buffers to stderr. `VG_(debugLog_vprintf)` scans the format string, parses flags, width, precision, and length modifiers, then dispatches specifiers. Integer output goes through `myvprintf_int64`; string output goes through `myvprintf_str` or `myvprintf_str_XML_simplistic`; floating-point output is intentionally limited to fixed notation with capped precision.

`VG_(debugLog)` first filters by `loglevel`. It builds a prefix containing self-hosting depth markers from `RUNNING_ON_VALGRIND`, process id, level, module name, and indentation. It then formats the caller's message through `VG_(debugLog_vprintf)` into `printf_buf`, flushing via `emit` as the buffer fills and once more at the end.

## Dependencies

The file intentionally includes only `pub_core_basics.h`, `pub_core_vkiscnums.h`, `pub_core_debuglog.h`, `pub_core_clreq.h`, and on Solaris `pub_core_vki.h`. It depends on target macros such as `VGP_amd64_linux`, syscall-number macros such as `__NR_write`, `VG_STRINGIFY`, basic Valgrind scalar types, `va_list`, and `RUNNING_ON_VALGRIND`. It avoids m_libc, malloc/free, higher-level message routing, and any module whose initialization order would be later than debuglog.

## Integration Points

The public interface is declared by `pub_core_debuglog.h` and is consumed by early startup code and modules that need diagnostic output before normal facilities are ready. `VG_(debugLog_getLevel)` is also used by other subsystems to decide whether to print extra internal statistics. XML mode integrates with command-line XML output expectations by changing `%ps` behavior, while `%pS` always performs the simple XML escaping.

## Risks

The main risk is initialization coupling: adding includes or calls into normal Valgrind services can create startup-order or allocation dependencies. The inline syscall assembly is architecture- and ABI-sensitive, including clobber lists, red-zone handling, register preservation, Darwin cancellation behavior, and Solaris restart behavior. The formatter is not a full libc `printf`; unsupported specifiers are silently ignored, `%pS` ignores width/flags, XML escaping only handles `&`, `<`, and `>`, and the floating-point implementation is intentionally approximate. `printf_buf` relies on frequent flushing and null termination; changes to buffering must preserve the no-allocation property.

## Test/Build Signals

Build coverage comes from compiling this file for each supported `VGP_*` target; unknown platforms fail with `# error Unknown platform`. Useful runtime signals are early startup debug output on stderr, correct clamping through `VG_(debugLog_startup)`, no output when `level > loglevel`, nested Valgrind prefix markers, and correct formatting for `%d`, `%u`, `%x`, `%p`, `%s`, `%S`, `%ps`, `%pS`, and `%f`. Regression testing should include XML and non-XML modes and at least one target whose raw syscall path differs from the host default.
