# Research: sources/valgrind/coregrind/pub_core_coredump.h

## Purpose
Declares the core dump generation entry point used when Valgrind needs to produce a client-visible core file after a fatal signal or similar event.

## Important APIs/Data Structures
The exported API is `VG_(make_coredump)(ThreadId tid, const vki_siginfo_t *si, ULong max_size)`.

## Control Flow
Signal or termination handling can call this with the affected thread, signal info, and size cap; implementation writes the dump.

## Dependencies
Includes `pub_core_basics.h` for `ThreadId` and `pub_core_vki.h` for kernel signal info types.

## Integration Points
Works with signal delivery, scheduler exit paths, thread state, and address-space segment enumeration.

## Risks
Core dump fidelity depends on correct thread, signal, register, and mapping state. Size limits and platform format details are outside this header but critical.

## Test/Build Signals
Build confirms kernel type availability. Runtime tests should force fatal signals and verify generated core presence, size limit behavior, and usable thread/signal metadata.
