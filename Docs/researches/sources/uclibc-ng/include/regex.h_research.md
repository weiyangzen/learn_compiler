# Research: sources/uclibc-ng/include/regex.h

## Purpose

`regex.h` defines GNU and POSIX regular expression types, syntax flags, match result structures, error codes, and function prototypes.

## Important APIs and Data Structures

Important types include `reg_syntax_t`, `reg_errcode_t`, `struct re_pattern_buffer/regex_t`, `GNU struct re_registers`, `and POSIX regmatch_t. Public APIs include GNU re_* functions when enabled and POSIX regcomp`, `regexec`, `regerror`, `and regfree. Flags cover REG_EXTENDED`, `REG_ICASE`, `REG_NEWLINE`, `REG_NOSUB`, and execution flags.

## Control Flow

Control flow is feature-driven: GNU syntax bit definitions and `re_*` APIs appear under `__USE_GNU`, POSIX APIs are always declared, and compatibility names appear under BSD/libc conditions.

## Dependencies

It depends on `<sys/types.h>` and libc feature macros. Actual matcher behavior is implemented in the regex library source.

## Integration Points

Integration points include `grep`/`sed`-like tools, libc regex implementation files, legacy GNU regex users, and the withdrawn `regexp.h` compatibility wrapper.

## Risks

Risks are ABI sensitivity in `struct re_pattern_buffer`, differing GNU versus POSIX semantics, optional hidden field names via `__REPB_PREFIX`, and error-code table synchronization with implementation code.

## Test and Build Signals

Signals are compiling POSIX and GNU regex users, running pattern compile/execute/error tests, and checking that `regfree` releases compiled buffers across success and failure paths.
