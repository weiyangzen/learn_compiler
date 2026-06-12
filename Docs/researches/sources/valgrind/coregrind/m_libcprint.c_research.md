# Research: sources/valgrind/coregrind/m_libcprint.c

## Purpose

`m_libcprint.c` implements Valgrind core printing, message formatting, output sink setup, XML output, fatal-option reporting, and minimal file-stream printing. It avoids libc `printf` and funnels all normal user/debug/XML output through Valgrind-managed descriptors, files, sockets, or gdbserver.

## Important APIs and Data Structures

- Global `OutputSink VG_(log_output_sink)` and `VG_(xml_output_sink)` hold the destination descriptor, sink kind, and expanded filename.
- `VG_(print_preamble)` emits text or XML run metadata: tool details, command line, process ids, options, platform information, and XML argument blocks.
- `VG_(init_log_xml_sinks)` resolves `--log-*` and `--xml-*` destinations, opening files or sockets and moving descriptors into the Valgrind-safe range.
- `VG_(vprintf)`, `VG_(printf)`, `VG_(vprintf_xml)`, `VG_(printf_xml)`, `VG_(emit)`, `VG_(vsprintf)`, `VG_(sprintf)`, `VG_(vsnprintf)`, `VG_(snprintf)`, and `VG_(vcbprintf)` are printf-family APIs backed by `VG_(debugLog_vprintf)`.
- `struct _VgFile`, `VG_(fopen)`, `VG_(vfprintf)`, `VG_(fprintf)`, and `VG_(fclose)` implement buffered file printing on top of `VG_(write)`.
- Message APIs `VG_(vmessage)`, `VG_(message)`, `VG_(fmsg)`, `VG_(umsg)`, `VG_(dmsg)`, `VG_(message_flush)`, `VG_(fmsg_bad_option)`, `VG_(fmsg_unknown_option)`, `VG_(err_missing_prog)`, and `VG_(err_config_error)` add Valgrind's line prefixes and fatal behavior.

## Control Flow

Startup chooses sinks through `VG_(init_log_xml_sinks)`: file and socket options are opened first, XML mode is validated, then descriptors are duplicated above `VG_(fd_hard_limit)`. Printing goes through a character callback from `VG_(debugLog_vprintf)` into a small buffer, then `send_bytes_to_logging_sink` writes to a descriptor, socket, or gdbserver. Socket write failures revert the sink to stderr.

`VG_(vmessage)` uses a persistent buffer so separate calls can complete the same line. At the start of each line it injects `==pid==`, `--pid--`, `**pid**`, or `valgrind:` style prefixes depending on message kind, optional elapsed-time stamps, and nested Valgrind depth.

## Dependencies

The file depends on version metadata, core options, client arguments, tool details, gdbserver output, file/socket wrappers, process timers and pids, allocation, machine architecture reporting, syscall error strings, and XML escaping through the custom printf formatter.

## Integration Points

This is the core messaging layer used by option parsing, startup diagnostics, tool messages, debug logs, fatal errors, and XML consumers. `VG_(logging_atfork_child)` integrates with the process module's atfork handling so child processes can silence or reopen inherited output files when `%p`-style filename expansion changes.

## Risks

Output correctness depends on sink state being updated before any user-visible message that assumes a destination. The persistent message buffer is global state and not naturally thread-safe. XML output relies on callers choosing escaped versus raw formats correctly, especially `usercomment`. `VG_(vsnprintf)` intentionally does not implement C99 return semantics, so callers must honor this file's documented convention.

## Test and Build Signals

Useful signals are successful option parsing for `--log-fd`, `--log-file`, `--log-socket`, `--xml=yes`, `--xml-file`, and child-fork logging cases. Regression output should retain stable prefixes, timestamps, XML escaping, and fatal error text. Build coverage should include OS-specific preamble code for Linux `/proc/version`, Darwin `sysctl`, and Solaris `uname`.
