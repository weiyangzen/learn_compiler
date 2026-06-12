# Research: sources/valgrind/coregrind/m_vki.c

## Purpose

`m_vki.c` is the minimal implementation companion for Valgrind's kernel-interface (`vki`) headers. Its main runtime role is to store variable page-size globals on selected Linux architectures and perform early consistency checks for signal-set and sigaction layouts.

## Important APIs and Data Structures

- `VKI_PAGE_SHIFT` and `VKI_PAGE_SIZE` are exported globals on ppc32/ppc64, arm64, mips32/mips64, and nanomips Linux builds where page size is determined at startup.
- `VG_(vki_do_initial_consistency_checks)()` asserts that Valgrind's `vki_sigset_t` and `vki_sigaction_*` definitions match platform expectations.
- Checked data structures include `vki_sigset_t`, `vki_sigaction_toK_t`, `vki_sigaction_fromK_t`, and native Darwin signal structs when applicable.

## Control Flow

Startup code calls `VG_(vki_do_initial_consistency_checks)()`. The function first validates platform-independent signal-set dimensions: total bits equal `_VKI_NSIG`, element width equals `_VKI_NSIG_BPW`, and element width is 32 or 64 bits. It then performs OS-specific assertions. Linux/Solaris/FreeBSD need no extra signal-set checks; Darwin verifies native `sigset_t` compatibility. Sigaction checks assert matching to-kernel/from-kernel sizes on Linux/FreeBSD/Solaris, Darwin's additional trampoline field, and hardwired `VKI_SIG_SETMASK` values for Darwin and Solaris assembly.

## Dependencies

The file depends on `pub_core_vki.h` for kernel-interface types and constants, `pub_core_libcassert.h` for `vg_assert`, and platform C library signal definitions on Darwin through included headers.

## Integration Points

The module supports signal handling code, syscall wrappers, and any code that depends on accurate kernel ABI constants. The page-size globals are used by architecture/OS code that cannot treat page size as a compile-time constant.

## Risks

Most failures here indicate a serious ABI-definition mismatch. Incorrect signal-set layout would break signal masking helpers, while incorrect sigaction layout would corrupt kernel signal-action syscalls. Hardwired assembly constants must stay synchronized with `vki` definitions. Page-size globals start with 4 KiB defaults and require startup code to update them on systems with different page sizes.

## Test and Build Signals

Build signals include platform-specific compilation across Linux, Darwin, Solaris, and FreeBSD. Runtime signals include passing the initial consistency assertions, correct signal mask behavior in `m_libcsignal.c`, successful signal handler installation/restoration, and correct behavior on variable-page-size architectures after page-size initialization.
