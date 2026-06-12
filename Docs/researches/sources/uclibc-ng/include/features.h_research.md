# Research: sources/uclibc-ng/include/features.h

## Purpose
`features.h is the central feature-test and compatibility header for uClibc-ng. It translates user macros such as _GNU_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `and _FILE_OFFSET_BITS into internal __USE_*` switches used by all other headers.

## Important APIs/data structures
The key outputs are macros, not functions: `__USE_ISOC*`, `__USE_POSIX*`, `__USE_XOPEN*`, `__USE_LARGEFILE*`, `__USE_FILE_OFFSET64`, `__USE_BSD`, `__USE_SVID`, `__USE_MISC`, `__USE_ATFILE`, `__USE_GNU`, `__USE_REENTRANT`, `__USE_TIME_BITS64`, `__GNUC_PREREQ`, `__CLANG_PREREQ`, `__GLIBC_PREREQ`, `and compatibility identifiers __UCLIBC__`, `__GNU_LIBRARY__`, `__GLIBC__`, `and __GLIBC_MINOR__`.

## Control flow
The header clears all internal feature flags, normalizes user-requested feature macros, expands `_GNU_SOURCE` into the broadest feature set, loads `<bits/uClibc_config.h>`, disables unsupported options, applies default BSD/SVID/POSIX behavior when no strict mode is requested, derives POSIX/XOpen tiers, and finally includes `<sys/cdefs.h>` for declaration helpers.

## Dependencies
It depends on uClibc configuration through `<bits/uClibc_config.h>` and on `<sys/cdefs.h>` for attributes, redirection macros, and C/C++ declaration support. Internal `_LIBC` builds include `<libc-internal.h>`.

## Integration points
Almost every public header includes this file. Its outputs determine which prototypes, typedefs, constants, and ABI redirects appear in `fcntl.h`, `grp.h`, `ftw.h`, `glob.h`, `errno.h`, and many others.

## Risks
Small macro changes have wide ABI and source-compatibility impact. uClibc deliberately advertises some glibc compatibility macros, so consumers may compile glibc-oriented code against uClibc and assume more behavior than exists. The file also forces `__OPTIMIZE_SIZE__`, which can affect inline decisions.

## Test/build signals
Preprocessor tests should enumerate feature macro combinations and assert expected `__USE_*` outputs. Full build signals include compiling representative POSIX, X/Open, GNU, large-file, reentrant, and time64 users. Regression tests should include strict ANSI mode and no-feature default mode.
