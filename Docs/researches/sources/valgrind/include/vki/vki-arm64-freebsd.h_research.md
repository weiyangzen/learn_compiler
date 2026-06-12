# Research: sources/valgrind/include/vki/vki-arm64-freebsd.h

## Purpose

This header defines the ARM64 FreeBSD kernel-interface ABI subset for Valgrind. It mirrors FreeBSD page sizing, signal sets, processor status flags, debug registers, general and floating-point register contexts, machine contexts, sigaction structures, VDSO timehands, and ARM64 hardware capability flags.

## Important APIs and Data Structures

- Page and signal constants include `VKI_PAGE_SHIFT`, `VKI_PAGE_SIZE`, `VKI_MINSIGSTKSZ`, `_VKI_NSIG`, `_VKI_NSIG_WORDS`, and `_VKI_NSIG_BPW`.
- `vki_sigset_t` stores the 128-signal FreeBSD set as four 32-bit words.
- Processor status constants include `VKI_PSR_IL`, `VKI_PSR_SS`, `VKI_PSR_V`, `VKI_PSR_C`, `VKI_PSR_Z`, `VKI_PSR_N`, and `VKI_PSR_FLAGS`.
- `vki_dbreg` models ARM64 debug breakpoints and watchpoints.
- `vki_gpregs`, `vki_fpregs`, `vki_mcontext`, and the `vki_user_regs_struct` macro define register state for ptrace, signal contexts, and core dumps.
- `vki_elf_greg_t`, `vki_elf_gregset_t`, and `vki_elf_fpregset_t` expose ELF register note types.
- `vki_sigaction_toK_t` and `vki_sigaction_fromK_t` alias `vki_sigaction_base`.
- `vki_bintime`, `vki_vdso_timehands`, `VKI_HWCAP_*`, and `VKI_HWCAP2_*` define VDSO timing and CPU-feature surfaces.

## Control Flow

The file has no executable control flow. Including it selects ARM64 FreeBSD ABI declarations that downstream code uses to copy register state, build signal frames, decode ptrace data, and report CPU capabilities. `VKI_ELF_NGREG` derives the number of ELF general registers from `vki_gpregs`, keeping the core-file view tied to the declared register layout.

## Dependencies

The header includes `vki-machine-types-arm64-freebsd.h`, which supplies `__vki_register_t`, `vki_uint*` types, `vki_time_t`, and other machine scalar definitions. It uses `__uint128_t` for SIMD/floating-point registers and standard-width integer spelling in the VDSO machine-data macro.

## Integration Points

This header integrates with ARM64 FreeBSD signal delivery, ptrace/core-dump register transport, floating-point state handling, VDSO time handling, and hardware capability exposure. The `vki_user_regs_struct` macro provides compatibility with code expecting a Linux-like register type name, while `vki_fpreg` compatibility helps consumers written for other FreeBSD architecture headers.

## Risks

- The file is newer than many adjacent headers and may have less historical coverage across FreeBSD ARM64 versions.
- The comment notes Linux floating-point context is smaller than FreeBSD's; assuming Linux layout would lose `fp_flags` and padding.
- Register and debug-register array sizes are ABI-sensitive and must match kernel headers exactly.
- HWCAP/HWCAP2 constants can drift as ARM64 features are added.

## Test and Build Signals

Build checks should target ARM64 FreeBSD and verify the included machine-types header provides all scalar types. ABI validation should compare sizes and offsets of `vki_sigset_t`, `vki_dbreg`, `vki_gpregs`, `vki_fpregs`, `vki_mcontext`, and `vki_vdso_timehands` against FreeBSD headers. Runtime signals include correct carry-flag syscall result interpretation, signal frame restoration, ptrace register transfer, core register notes, VDSO time reads, and CPU feature reporting.
