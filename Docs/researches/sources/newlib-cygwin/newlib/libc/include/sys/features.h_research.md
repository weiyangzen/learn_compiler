# Research: sources/newlib-cygwin/newlib/libc/include/sys/features.h

## Purpose
This header implements Newlib's feature-test macro policy. It translates public macros such as `_GNU_SOURCE`, `_DEFAULT_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, and ISO mode selections into internal visibility macros and advertised POSIX/XSI capability constants.

## Important APIs/Data Structures
Important macros include `__GNUC_PREREQ`, `__ATFILE_VISIBLE`, `__BSD_VISIBLE`, `__GNU_VISIBLE`, `__ISO_C_VISIBLE`, `__LARGEFILE_VISIBLE`, `__MISC_VISIBLE`, `__POSIX_VISIBLE`, `__SVID_VISIBLE`, `__XSI_VISIBLE`, and `__SSP_FORTIFY_LEVEL`. It also publishes `_POSIX_VERSION`, `_POSIX2_VERSION`, `_XOPEN_VERSION`, many `_POSIX_*` option constants, width-environment constants, and `__STDC_ISO_10646__` on Cygwin.

## Control Flow
The preprocessor first normalizes source macros, with `_GNU_SOURCE` enabling nearly everything and default mode selecting POSIX.1-2024 plus extensions. It then computes internal visibility levels and finally emits target-specific capability constants for RTEMS, XMK, SVR4, and Cygwin.

## Dependencies
It includes `_newlib_version.h` and depends on compiler language macros, optimization macros for fortify, and target macros such as `__CYGWIN__`, `__rtems__`, and `__XMK__`.

## Integration Points
All public headers use the internal visibility macros to decide which declarations to expose. `sys/config.h`, `sys/stat.h`, `sys/signal.h`, `sys/time.h`, `sys/unistd.h`, `tar.h`, and many others integrate through this policy layer.

## Risks
Feature-test behavior is a compatibility contract. Changing defaults or visibility thresholds can expose or hide APIs, alter namespace pollution, and break strict standards builds. The POSIX.1-2024 default is especially broad and can affect legacy code.

## Test/Build Signals
Header conformance tests should compile representative APIs under strict ANSI, POSIX.1-1990/2001/2008/2024, XSI, GNU, BSD/default, and C++ modes. Fortify builds should verify `__SSP_FORTIFY_LEVEL` only activates under the intended optimization/compiler conditions.
