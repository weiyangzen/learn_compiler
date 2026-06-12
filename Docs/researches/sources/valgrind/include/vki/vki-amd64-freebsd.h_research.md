# Research: sources/valgrind/include/vki/vki-amd64-freebsd.h

## Purpose

This header defines the AMD64 FreeBSD portion of Valgrind's kernel-interface (`vki`) ABI surface. It mirrors FreeBSD page, signal, register, floating-point, ELF, machine context, sigaction, and VDSO timehands layouts so Valgrind can reason about kernel-facing data without including native kernel headers directly in tool code.

## Important APIs and Data Structures

- Page and signal constants include `VKI_PAGE_SHIFT`, `VKI_PAGE_SIZE`, `VKI_MINSIGSTKSZ`, `_VKI_NSIG`, `_VKI_NSIG_WORDS`, and `_VKI_NSIG_BPW`.
- `vki_sigset_t` stores 128 FreeBSD signals as four 32-bit words.
- `_vki_fpstate`, `vki_fpreg`, and `vki_dbreg` model floating-point, SIMD, and debug-register state.
- `vki_sigcontext`, `vki_mcontext`, and `vki_user_regs_struct` expose AMD64 register state used by signals, ptrace, and core dumping.
- `vki_elf_greg_t`, `vki_elf_gregset_t`, and `vki_elf_fpregset_t` map register structures to ELF core-note shapes.
- `vki_sigaction_toK_t` and `vki_sigaction_fromK_t` are aliases of `vki_sigaction_base`.
- `vki_bintime` and `vki_vdso_timehands` describe FreeBSD VDSO timing data.

## Control Flow

There is no executable control flow in this header. Its declarations are selected by including the AMD64 FreeBSD platform header, after which syscall wrappers, signal handling code, ptrace/core logic, and VDSO code can read and write structures with the expected kernel ABI layout. The `VKI_ELF_NGREG` macro computes the general-register count from the user register structure, tying core-file layout to the struct declaration.

## Dependencies

The header includes `vki-machine-types-amd64-freebsd.h`, which supplies `vki_register_t`, integer aliases, and FreeBSD scalar kernel types such as `vki_time_t`. The VDSO structures depend on the local `VKI_VDSO_TIMEHANDS_MD` macro for AMD64-specific fields.

## Integration Points

This file integrates with Valgrind's FreeBSD AMD64 signal delivery and return paths, register get/set handling, ELF core generation, and VDSO time emulation or inspection. The sigaction aliases are the kernel-facing types for installing and reading signal handlers. `VKI_AT_SYSINFO` and VDSO timehands structures provide auxiliary-vector and fast-time integration points.

## Risks

- ABI layout drift against supported FreeBSD versions can break signal frames, ptrace register transfer, or core files.
- Several structures use plain `long` and `unsigned long`; their correctness assumes AMD64 FreeBSD data-model sizes.
- Floating-point state alignment is noted but not explicitly enforced in the struct declaration, which can matter for low-level context copying.
- FreeBSD comments mention trap fields becoming less meaningful on some versions, so consumers should not overinterpret stale fields.

## Test and Build Signals

Build checks should compile AMD64 FreeBSD targets with this header and verify no host-header name collisions. ABI tests should compare `sizeof` and field offsets for `vki_sigset_t`, `vki_sigcontext`, `vki_mcontext`, `_vki_fpstate`, `vki_user_regs_struct`, and `vki_vdso_timehands` against the supported FreeBSD headers. Runtime signals include successful signal delivery/return, ptrace register reads, core-file register notes, and VDSO time reads.
