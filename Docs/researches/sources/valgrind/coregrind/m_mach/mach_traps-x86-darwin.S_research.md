# Research: sources/valgrind/coregrind/m_mach/mach_traps-x86-darwin.S

## Purpose

`mach_traps-x86-darwin.S` defines 32-bit x86 Darwin assembly entry points for Mach traps used by Valgrind, bypassing libSystem wrappers.

## Important APIs and Data Structures

- Exported symbols include `_task_self_trap`, `_host_self_trap`, `_thread_self_trap`, `_mach_msg_trap`, `_mach_reply_port`, `_swtch_pri`, `_semaphore_wait`, `_semaphore_signal`, `_semaphore_signal_thread`, and `_semaphore_wait_signal`.
- The file uses hard-coded negative Mach trap numbers in `%eax` and invokes `int $0x81`.

## Control Flow

Each wrapper loads a trap number, executes the Darwin Mach trap interrupt, and returns to the caller. There is no wrapper-level retry or result conversion.

## Dependencies

The assembly includes `pub_core_basics_asm.h`, is compiled only for `VGP_x86_darwin`, and marks the stack non-executable with `MARK_STACK_NO_EXEC`.

## Integration Points

These symbols back the same C-level Mach support as the AMD64 trap file: task/thread port initialization, Mach message transport, reply port allocation, and semaphore calls.

## Risks

The file comments note that it should use `__NR_` constants rather than direct numbers. Hard-coded trap values are fragile if the target ABI assumptions change. This file is only relevant to legacy 32-bit Darwin support, so build coverage may be sparse.

## Test and Build Signals

Signals include successful x86 Darwin builds, link resolution for all trap symbols, valid Mach self ports, working `mach_msg` calls, and no executable-stack requirement from the assembly object.
