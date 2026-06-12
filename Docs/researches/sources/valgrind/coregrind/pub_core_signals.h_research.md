# Research: sources/valgrind/coregrind/pub_core_signals.h

## Purpose
Declares core POSIX signal handling, synthetic fault delivery, signal syscalls, and stack extension hooks.

## Important APIs/Data Structures
Exports `VG_(max_signal)`, `VG_(signame)`, internal high-signal macros `VG_SIGVGKILL`/`VG_SIGVGRTUSERMAX`, startup/polling functions, fake signal syscalls, queued-signal clearing, synthetic signal/fault functions, `VG_(extend_stack)`, and `VG_(set_default_handler)`.

## Control Flow
Startup initializes signal handling. Scheduler polls pending signals and may create signal frames. Synthetic faults longjmp back to scheduler so delivery follows normal signal paths.

## Dependencies
Includes `pub_tool_signals.h` and `pub_core_vki.h`.

## Integration Points
Works with scheduler, gdbserver signal reporting, sigframe creation, syscall wrappers, stack growth, and thread kill/wakeup mechanisms.

## Risks
Synthetic fault functions do not return. Internal signal numbers depend on `max_signal`. Stack extension and default-handler forcing must respect client semantics.

## Test/Build Signals
Tests should cover signal names, delivery polling, sigaction/procmask/altstack syscalls, synthetic SEGV/SIGILL/SIGTRAP/SIGBUS/SIGFPE, stack growth, and fatal signal handling.
