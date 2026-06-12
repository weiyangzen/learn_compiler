# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/siginfo.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/siginfo.h` defines siginfo_t layout and signal-code constants for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `__have_sigval_t`, `__have_siginfo_t`, `__SI_MAX_SIZE`, `__SI_PAD_SIZE`, `si_pid`, `si_uid`, `si_timerid`, `si_overrun`, `si_status`, `si_utime`, `si_stime`, `si_value`, `si_int`, `si_ptr`, `si_addr`, `si_band`.
- Declares data records including `sigval`, `siginfo`, `sigevent`.
- Exposes typedefs such as `sigval_t`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#if !defined _SIGNAL_H && !defined __need_siginfo_t \`, `#if (!defined __have_sigval_t \`, `#if (!defined __have_siginfo_t \`, `#if (defined _SIGNAL_H || defined __need_sigevent_t) \`, `# if __WORDSIZE == 64`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- Signal-related definitions are tightly coupled to kernel signal frame layout and user-visible signal numbering.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
