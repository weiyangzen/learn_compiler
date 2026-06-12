# Research: sources/valgrind/include/pub_tool_machine.h

## Purpose

`pub_tool_machine.h` exposes machine and guest-state utilities to tools, including instruction-size constants, client-request instruction sizes, stack redzone sizes, guest IP/SP accessors, shadow-register access, thread stack bounds, and host CPU/VEX architecture information.

## Important APIs and Data Structures

Compile-time constants include `VG_MIN_INSTR_SZB`, `VG_MAX_INSTR_SZB`, `VG_CLREQ_SZB`, and `VG_STACK_REDZONE_SZB`, selected per `VGP_*` platform. APIs include `VG_(get_IP)`, `VG_(get_SP)`, `VG_(get_SP_s1)`, `VG_(set_SP_s1)`, `VG_(get_shadow_regs_area)`, `VG_(set_shadow_regs_area)`, `VG_(apply_to_GP_regs)`, stack iterators `VG_(thread_stack_reset_iter)` and `VG_(thread_stack_next)`, stack/altstack accessors, `VG_(fnptr_to_fnentry)`, `VG_(machine_get_size_of_largest_guest_register)`, and `VG_(machine_get_VexArchInfo)`.

## Control Flow

Tools read or update guest state by thread id and shadow number, iterate live thread stacks through a reset/next protocol, or request VEX architecture details. Compile-time branches define instruction and ABI constants for the target platform before runtime code is compiled.

## Dependencies

It includes `pub_tool_basics.h` and `libvex.h` for `VexArch` and `VexArchInfo`. It depends on platform macros and core thread/guest-state storage.

## Integration Points

Instrumentation, stack scanning, leak checking, shadow-register management, client request decoding, and architecture-specific wrappers rely on this header. `fnptr_to_fnentry` integrates with ABI differences such as ppc64 function descriptors.

## Risks

Wrong platform constants break instruction decoding, client request recognition, or stack redzone handling. Shadow-register area APIs require correct offsets and sizes into guest state. `apply_to_GP_regs` is documented as Memcheck-specific and should not be treated as a general root scanner without understanding its semantics.

## Test and Build Signals

Signals include per-architecture builds, client request tests, stack-bound iteration tests, shadow-state get/set tests, leak-check root scanning, and VEX architecture info consistency checks.
