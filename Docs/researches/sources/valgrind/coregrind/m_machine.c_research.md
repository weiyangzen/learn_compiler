# Research: sources/valgrind/coregrind/m_machine.c

## Purpose
`m_machine.c` is Valgrind coregrind's host/guest machine abstraction layer. It exposes uniform access to guest instruction, stack, frame, unwind, shadow-register, and thread-stack state while also detecting host CPU capabilities and converting them into `VexArch`/`VexArchInfo` settings for LibVEX translation.

## Important APIs/Data Structures
- `VG_(get_IP)`, `VG_(get_SP)`, `VG_(get_FP)`, `VG_(set_IP)`, and `VG_(set_SP)` read and update architecture-specific guest PC/SP/FP fields through the generic `VG_INSTR_PTR`, `VG_STACK_PTR`, and `VG_FRAME_PTR` macros.
- `VG_(get_SP_s1)` and `VG_(set_SP_s1)` access shadow register set 1, used by tools and gdbserver-style shadow-register handling.
- `VG_(get_UnwindStartRegs)` fills an `UnwindStartRegs` snapshot with architecture-specific PC, SP, frame/link/register values needed by stack unwinding.
- `VG_(get_shadow_regs_area)` and `VG_(set_shadow_regs_area)` copy byte ranges between tool callers and `arch.vex`, `arch.vex_shadow1`, or `arch.vex_shadow2`, bounded by `sizeof(VexGuestArchState)`.
- `VG_(apply_to_GP_regs)` walks live or exit-process threads and applies a callback to every general-purpose register named by the active guest architecture.
- `VG_(thread_stack_reset_iter)`, `VG_(thread_stack_next)`, `VG_(thread_get_stack_max)`, `VG_(thread_get_stack_size)`, `VG_(thread_get_altstack_min)`, and `VG_(thread_get_altstack_size)` provide thread stack enumeration and per-thread stack metadata.
- Static machine state is `hwcaps_done`, `va`, and `vai`; exported per-architecture flags include `VG_(machine_x86_have_mxcsr)`, `VG_(machine_ppc32_has_FP)`, `VG_(machine_ppc32_has_VMX)`, `VG_(machine_ppc64_has_VMX)`, and `VG_(machine_arm_archlevel)`.
- `VG_(machine_get_hwcaps)` probes the host and records `VexArchInfo`; `VG_(machine_get_VexArchInfo)` retrieves it after probing.
- `VG_(machine_get_size_of_largest_guest_register)` returns the maximum guest-register memory-transfer size for cache simulation tools.
- `VG_(fnptr_to_fnentry)` normalizes function pointers to real entry addresses, notably dereferencing PPC64 big-endian function descriptors.

## Control Flow
The simple register accessors directly index `VG_(threads)[tid].arch` and rely on architecture macros to choose the right VEX guest-state field. Unwind setup is a compile-time architecture switch that copies the canonical PC/SP plus frame, link, return-address, or helper registers into the common `UnwindStartRegs` layout.

Shadow-register copying validates the thread id, shadow number, offset, and size, then calculates a pointer into one of the three VEX guest-state copies and uses `VG_(memcpy)`. General-purpose register enumeration has a small outer loop over `VG_N_THREADS`; per-thread callbacks are expanded by architecture-specific register lists.

`VG_(machine_get_hwcaps)` is one-shot: it asserts `hwcaps_done == False`, sets default `VexArchInfo`, then enters an architecture-specific probe block. x86 and amd64 use CPUID and, on amd64, XGETBV to ensure OS-enabled AVX state. PPC, ARM, ARM64, and MIPS paths temporarily install SIGILL or SIGFPE handlers and use `VG_MINIMAL_SETJMP`/`VG_MINIMAL_LONGJMP` around test instructions. S390X parses `/proc/cpuinfo` for machine model and uses STFLE to detect facilities. MIPS and ARM64 also parse `/proc/cpuinfo` for CPU families or Cavium fallback LLSC. Each path sets `va`, `vai.endness`, `vai.hwcaps`, cache info, and any special fields before returning success or failure.

Post-probe setters refine VEX information when auxv or init-image code supplies data not safely probed here, such as PPC instruction cache line size, PPC64 SCV support, or ARM NEON availability. Consumers later call `VG_(machine_get_VexArchInfo)` and `VG_(machine_get_size_of_largest_guest_register)` after `hwcaps_done` is true.

## Dependencies
- Thread state and architecture storage from `pub_core_threadstate.h` and `VG_(threads)`.
- VEX guest-state layouts, `VexArch`, `VexArchInfo`, hwcap constants, and LibVEX default/cache helpers.
- Core libc wrappers for memory, strings, file I/O, `/proc/cpuinfo`, signal handling, assertions, debug logging, and allocation.
- `pub_core_cpuid.h` for x86/amd64 CPUID probing.
- `libvex_guest_arm64_sysregs.h` for ARM64 system-register field decoding.
- OS/architecture preprocessor macros such as `VGA_amd64`, `VGP_arm64_linux`, `VKI_LITTLE_ENDIAN`, and `VGO_freebsd`.

## Integration Points
- `m_main.c` calls `VG_(machine_get_hwcaps)` early in startup before client signal state is installed, then passes `VG_(machine_get_VexArchInfo)` results into image creation and LibVEX setup.
- Stack unwinding, error reporting, gdbserver, scheduler diagnostics, and tools consume `VG_(get_UnwindStartRegs)`, IP/SP accessors, and stack enumeration.
- Cachegrind and Callgrind depend on `VG_(machine_get_size_of_largest_guest_register)` to choose cache-line assumptions that can handle guest register spills.
- Init-image code supplies late PPC/PPC64/ARM details through `VG_(machine_ppc32_set_clszB)`, `VG_(machine_ppc64_set_clszB)`, `VG_(machine_ppc64_set_scv_support)`, and `VG_(machine_arm_set_has_NEON)`.
- Function-pointer normalization supports code that needs a real executable entry point across ABI differences.

## Risks
- Hardware probing temporarily changes signal masks and handlers; any ordering change that runs this after client signal setup could corrupt client-visible state.
- `VG_(machine_get_hwcaps)` is deliberately single-use and guarded by `hwcaps_done`; repeated or early consumers will assert.
- Many paths rely on inline assembly, exact CPUID/XGETBV/STFLE semantics, auxv-derived details, and `/proc/cpuinfo` text formats, so new CPUs or kernels can be misclassified.
- Shadow-register area access is byte-offset based; callers must use VEX guest-state offsets that match the active build architecture.
- General-purpose register callback coverage is manually maintained per architecture and can silently miss new guest-state registers.
- Some architecture paths intentionally make conservative assumptions, such as ARM returning 16-byte largest registers regardless of NEON probing.

## Test/Build Signals
- Successful startup should log architecture and hwcap strings through `VG_(machine_get_hwcaps)` and continue past the unsupported-CPU check in `m_main.c`.
- Cross-architecture builds exercise extensive `#if` coverage; compile failures commonly indicate missing register fields, hwcap constants, or inline-assembly constraints.
- Runtime smoke tests should cover stack traces, gdbserver register inspection, and tool callbacks that iterate GP registers.
- CPU feature tests should verify x86 SSE/AVX gating, PPC dcbz/cache-line fields, ARM/ARM64 optional features, MIPS `/proc/cpuinfo` parsing, and S390X facility detection on matching hosts.
- Assertion failures around `hwcaps_done`, shadow-register bounds, or signal restoration are strong indicators of startup ordering or ABI drift.
