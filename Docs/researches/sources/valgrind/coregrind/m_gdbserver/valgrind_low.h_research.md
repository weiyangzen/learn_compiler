# Research: sources/valgrind/coregrind/m_gdbserver/valgrind_low.h

## Purpose

`valgrind_low.h` defines the architecture-specific "low" interface used by Valgrind's embedded gdbserver to inspect and modify guest state. It is the contract between generic gdbserver protocol handling and per-architecture implementations such as x86, amd64, ARM, PPC, S390, MIPS, NanoMIPS, and RISC-V.

## Important APIs/data structures

- `struct valgrind_target_ops` is the central vtable for architecture behavior.
- `num_regs`, `stack_pointer_regno`, and `reg_defs` describe the register file presented to GDB.
- `transfer_register(ThreadId tid, int regno, void *buf, transfer_direction dir, int size, Bool *mod)` copies one register between guest state and a GDB packet buffer and reports whether the destination changed.
- `get_pc()` and `set_pc(CORE_ADDR newpc)` expose instruction pointer access.
- `arch_string` optionally reports the target architecture string to GDB.
- `target_xml(Bool shadow_mode)` optionally returns GDB target XML, including shadow register sets when requested.
- `target_get_dtv(ThreadState *tst)` returns an architecture/libpthread-specific TLS dynamic-thread-vector address when supported.
- `*_init_architecture(struct valgrind_target_ops *target)` declarations let each supported architecture populate the vtable.

## Control flow

This header does not execute code. Generic gdbserver setup allocates or owns a `valgrind_target_ops`, calls the selected architecture's init function, and then routes register, PC, XML, architecture-name, and TLS queries through the populated callbacks.

## Dependencies

The header includes `pub_core_basics.h` for `ThreadId` and Valgrind scalar types and `server.h` for `CORE_ADDR`, `struct reg`, and `transfer_direction`. It refers to `ThreadState`, so users must include it in a context where thread state declarations are visible through the gdbserver/core headers.

## Integration points

The vtable is consumed by Valgrind's gdbserver protocol implementation. Architecture-specific source files are responsible for filling it consistently with the GDB remote protocol register order, target XML, and guest-state layout. TLS support integrates with libpthread/glibc layout assumptions through `target_get_dtv`.

## Risks

The TLS/DTV callback is explicitly based on hardcoded architecture and pthread-library offsets, so libc layout changes can break debugger TLS inspection. Register numbering, XML descriptions, and transfer sizes must remain synchronized with both GDB expectations and VEX guest-state structs. A missing or inaccurate `target_xml` can make GDB reject or misinterpret register packets on architectures that require XML.

## Test/build signals

Build coverage comes from compiling gdbserver support for each declared architecture initializer. Runtime signals include successful GDB attachment, correct `g`/`G` register packet handling, PC reads and writes, usable target XML where mandatory, and correct TLS variable inspection when `target_get_dtv` is implemented.
