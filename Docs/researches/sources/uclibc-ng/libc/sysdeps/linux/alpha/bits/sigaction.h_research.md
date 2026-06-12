# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/sigaction.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/sigaction.h` defines signal action flags, handler fields, and sigset sizing for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `sa_handler`, `sa_sigaction`, `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, `SA_RESETHAND`, `SA_INTERRUPT`, `SA_NOMASK`, `SA_ONESHOT`, `SA_STACK`, `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`.
- Declares data records including `sigaction`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SIGNAL_H`, `#ifdef __USE_POSIX199309`, `#if defined __USE_UNIX98 || defined __USE_MISC`, `#ifdef __USE_MISC`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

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
