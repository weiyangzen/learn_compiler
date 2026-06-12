# Research: sources/valgrind/coregrind/m_gdbserver/signals.c

## Purpose
`signals.c` translates between GDB's `enum target_signal`, symbolic signal names, remote protocol signal numbers, and Valgrind host `VKI_*` signal values. It lets the gdbserver report guest stops portably while still delivering the correct platform signal back to the guest when GDB resumes execution.

## Important APIs/data structures
- `signals[]` maps `enum target_signal` order to printable names and descriptions; it must match `gdb/signals.h`.
- `target_signal_to_name` returns a symbolic GDB signal name.
- `target_signal_from_name` parses symbolic names such as `SIGSEGV`.
- `target_signal_from_host` maps Valgrind `VKI_*` host signal numbers and selected Mach exception encodings to `enum target_signal`.
- `target_signal_to_host_p` tests whether a GDB target signal has a host equivalent.
- `target_signal_to_host` maps a target signal back to a host signal, warning on unsupported values.
- `target_signal_from_command` permits only numeric signals 1 through 15 for command input.

## Control flow
The primary stop path calls `target_signal_from_host` when Valgrind has a `vki_siginfo_t` signal and needs a remote protocol stop reply. The resume path may call `target_signal_to_host` when GDB asks to deliver a signal back. Symbolic command parsing goes through `target_signal_from_name` or `target_signal_from_command`, depending on whether GDB-side input is textual or numeric.

## Dependencies
The file includes `server.h`, which supplies Valgrind libc replacements, `warning`, and `error`. Platform availability is guarded with `#if defined(VKI_...)` and Darwin-specific compatibility for `SIGPOLL`.

## Integration points
`target.c` uses `target_signal_from_host` from `valgrind_wait` and process-exit reporting. Protocol code declared through `server.h` uses the exported conversion routines to prepare resume replies and handle user signal commands.

## Risks
The `signals[]` table is order-sensitive: any mismatch with `enum target_signal` corrupts names and protocol conversions. Real-time signal handling assumes GDB's target realtime enum ranges align with numeric ranges 32, 33-63, and 64-127, with platform bounds checked by `VKI_SIGRTMIN` and `VKI_SIGRTMAX`. Unsupported signals degrade to warnings or `TARGET_SIGNAL_UNKNOWN`, which can affect debugger control of rare platform signals.

## Test/build signals
Useful build signals are successful compilation across Linux, Darwin, and other Valgrind-supported platforms with different `VKI_*` definitions. Runtime signals include correct reporting for common faults (`SIGTRAP`, `SIGSEGV`, `SIGBUS`, `SIGILL`), user-generated signal delivery through GDB, and validation that unknown host signals produce warnings instead of crashes.
