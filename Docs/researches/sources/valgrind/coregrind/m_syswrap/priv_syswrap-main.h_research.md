# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-main.h

## Purpose
This header exports private functions from syscall wrapper main logic. It provides restart and signal-mask utilities needed by architecture and OS-specific syscall wrapping code.

## Important APIs/Data Structures
`ML_(fixup_guest_state_to_restart_syscall)(ThreadArchState* arch)` adjusts guest registers so an interrupted syscall can be restarted.

`VG_(sanitize_client_sigmask)(vki_sigset_t *mask)` cleans a client signal mask before use.

On Darwin, `ML_(wqthread_continue_NORETURN)(ThreadId tid)` returns control to scheduling flow after a workqueue thread-return syscall.

## Control Flow
The header has declarations only. Runtime flow is driven elsewhere: interruption handling calls the restart fixup, signal mask setup calls the sanitizer, and Darwin workqueue return code jumps through the noreturn continuation.

## Dependencies
It includes `pub_core_basics.h` for `ThreadId` and `pub_core_threadstate.h` for `ThreadArchState`. Darwin-only code depends on `VGO_darwin`.

## Integration Points
The restart fixup integrates with the `blksys_*` label ranges exported by architecture syscall trampoline assembly. Signal-mask sanitization supports the PRE/syscall/POST masking protocol used around client syscalls.

## Risks
Restart fixup is architecture-sensitive: moving the wrong instruction pointer or syscall register can duplicate or skip a client syscall. Signal-mask sanitization must preserve client-visible semantics while protecting Valgrind-required signals.

## Test/Build Signals
Build signals include successful inclusion from syscall-main and platform-specific sources. Runtime signals include interrupted blocking syscall tests, signal delivery during syscalls, and Darwin workqueue thread-return tests.
