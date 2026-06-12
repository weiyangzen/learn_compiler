# Research: sources/valgrind/coregrind/m_cpuid.S

## Purpose
This assembly file exposes low-level CPUID helpers for x86 and amd64 builds. It lets C code detect CPUID availability and query CPUID leaves without depending on compiler intrinsics.

## Important APIs and Data Structures
- `VG_(has_cpuid)(void)` returns whether CPUID is available.
- `VG_(cpuid)(UInt eax, UInt ecx, UInt *eax_ret, UInt *ebx_ret, UInt *ecx_ret, UInt *edx_ret)` executes CPUID and stores non-null output registers.
- There are no persistent data structures.

## Control Flow
- On 32-bit x86, `VG_(has_cpuid)` toggles the EFLAGS ID bit and checks whether the change sticks.
- On amd64, `VG_(has_cpuid)` returns true unconditionally because CPUID is part of the architecture baseline.
- On x86, `VG_(cpuid)` saves caller registers, loads input `eax` and `ecx`, executes `cpuid`, conditionally stores each output pointer, restores registers, and returns.
- On amd64, `VG_(cpuid)` adapts the System V argument registers, preserves `rbx`, executes `cpuid`, conditionally stores outputs, restores, and returns.
- `MARK_STACK_NO_EXEC` emits metadata indicating the object does not require an executable stack.

## Dependencies
- Includes `pub_core_basics_asm.h` for symbol decoration and stack metadata macros.
- Compiles only for `VGA_x86` or `VGA_amd64`.

## Integration Points
- `m_cache.c` uses these helpers for cache topology detection on x86/amd64.
- Other CPU feature detection code can include `pub_core_cpuid.h` and call these symbols.
- The functions form an ABI boundary between C code and architecture-specific register conventions.

## Risks
- Register preservation must match platform ABI; `ebx/rbx` is especially important because CPUID overwrites it.
- Output pointers are optional, so null checks must remain before stores.
- The x86 EFLAGS probing sequence must restore flags exactly to avoid side effects.
- This file provides no implementation for non-x86 architectures; callers must be guarded.

## Test and Build Signals
- x86 and amd64 assembly builds should link these symbols.
- Runtime tests can compare vendor strings and CPUID leaves against compiler intrinsic or OS-provided values.
- Cache autodetection success in `m_cache.c` is an indirect integration signal.
- Executable-stack checks should confirm the object does not request an executable stack.
