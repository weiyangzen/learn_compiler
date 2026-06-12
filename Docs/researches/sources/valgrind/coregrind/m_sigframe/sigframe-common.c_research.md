# Research: sources/valgrind/coregrind/m_sigframe/sigframe-common.c

## Purpose
This file contains the shared signal-frame stack-management helper used by most Valgrind per-platform signal-frame implementations. Its role is not to define an ABI frame layout, but to ensure that the memory range selected by an architecture-specific `VG_(sigframe_create)` is usable client stack memory and to notify Valgrind tools that a signal-frame stack allocation exists.

## Important APIs/Data Structures
The central API is `ML_(sf_maybe_extend_stack)(const ThreadState *tst, Addr addr, SizeT size, UInt flags)`. On Linux, Solaris, and FreeBSD it validates or extends the client stack segment around `addr`; on Darwin it only emits tracking events and returns success. The private helper `track_frame_memory(Addr addr, SizeT size, ThreadId tid)` emits `VG_TRACK(new_mem_stack_signal, ...)`, offset by `VG_STACK_REDZONE_SZB` so tools see the signal stack allocation without incorrectly covering the previous frame redzone.

The function uses `ThreadState`, `ThreadId`, `NSegment`, Valgrind address-space metadata, `VKI_SA_ONSTACK`, and client protection flags.

## Control Flow
For Linux/Solaris/FreeBSD, the helper first distinguishes alternate signal stacks from normal stack growth. If `VKI_SA_ONSTACK` is set, it only finds the containing segment because alternate stacks are not extended. If the address is in an extensible client stack, it asks `VG_(extend_stack)` to grow it and then rechecks the segment. If the address is already in a readable/writable client segment, it accepts the segment as an explicitly managed pthread-style stack. Otherwise, stack setup fails.

On failure, it prints a user message, resets `SIGSEGV` to its default handler, synthesizes a mapping fault at the requested address, and returns `False`. On success, it tracks the allocated signal-frame memory and returns `True`.

## Dependencies
The file depends on `pub_core_aspacemgr.h` for segment lookup and validation, `pub_core_signals.h` for stack extension and fault synthesis, `pub_core_tooliface.h` for `VG_TRACK`, `pub_core_machine.h` for `VG_STACK_REDZONE_SZB`, and `priv_sigframe.h` for the module-local declaration.

## Integration Points
Architecture-specific files call this helper before writing their platform frame. It is the common contract between signal delivery, stack growth, address-space management, and client memory tracking. Its failure path deliberately routes back into Valgrind's signal machinery by synthesizing a fatal `SIGSEGV` rather than letting frame construction continue on unmapped memory.

## Risks
The main risk is stack classification accuracy. Alternate stacks cannot be grown, so an undersized altstack becomes a fatal synthetic fault. Explicit pthread stacks are accepted based on current segment permissions rather than growth semantics. Incorrect redzone sizing or missed calls would affect tools such as Memcheck and Massif because they rely on stack lifetime notifications.

## Test/Build Signals
This file is conditionally compiled for supported OS families and has an `#error` for unknown OS targets. Useful test signals include signal delivery on normal stacks, alternate stacks, undersized stacks, pthread-created stacks, and tool-visible stack lifetime events around signal entry and return.
