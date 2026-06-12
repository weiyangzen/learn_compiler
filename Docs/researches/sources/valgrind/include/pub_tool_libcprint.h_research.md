# Research: sources/valgrind/include/pub_tool_libcprint.h

## Purpose

`pub_tool_libcprint.h` declares Valgrind's printf-style formatting and output APIs for tools. It separates raw formatting, log-prefixed user messages, XML-aware output, file output, callback sinks, and syscall-result formatting.

## Important APIs and Data Structures

Formatting APIs include `VG_(sprintf)`, `VG_(vsprintf)`, `VG_(snprintf)`, and `VG_(vsnprintf)`. Output APIs include `VG_(printf)`, `VG_(vprintf)`, `VG_(printf_xml)`, `VG_(vprintf_xml)`, `VG_(emit)`, `VG_(vcbprintf)`, `VG_(message)`, `VG_(vmessage)`, `VG_(fmsg)`, `VG_(fmsg_bad_option)`, `VG_(umsg)`, `VG_(dmsg)`, and `VG_(message_flush)`. `VgMsgKind` controls prefixes for fail, user, debug, and client messages. `VgFile` is an opaque file handle used by `VG_(fopen)`, `VG_(fclose)`, `VG_(fprintf)`, and `VG_(vfprintf)`. `VG_(sr_as_string)` formats `SysRes` in a static buffer.

## Control Flow

Callers format into buffers or send messages through Valgrind's configured output sink. `VG_(emit)` chooses normal, XML, or gdb output based on runtime output state. `VG_(fmsg_bad_option)` reports invalid option values and can terminate parsing in early or processing modes.

## Dependencies

It includes `pub_tool_basics.h` for `VG_`, `SysRes`, `HChar`, varargs support, and `PRINTF_CHECK`. It depends on command-line output settings such as XML mode and log-output sink state.

## Integration Points

Option parsing, error reports, gdb monitor output, startup/preamble/postamble messages, XML-capable tools, and internal diagnostics all use these APIs instead of host stdio. The `PRINTF_CHECK` annotations integrate with compiler format checking.

## Risks

The supported format syntax is a subset of libc printf plus Valgrind-specific `%pS` and `%ps`; callers should not assume arbitrary libc extensions. `VG_(sr_as_string)` returns a static buffer overwritten by the next call. Unprefixed `VG_(printf)` should be used sparingly for cases such as usage output.

## Test and Build Signals

Signals include format coverage tests, XML escaping tests for `%pS` and `%ps`, output-prefix golden tests, log-file/socket/fd routing, option-error behavior, and compiler warnings from mismatched `PRINTF_CHECK` arguments.
