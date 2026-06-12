# Research: sources/newlib-cygwin/winsup/cygwin/include/regex.h

## Purpose
Declares POSIX regular-expression types, compile/execute flags, error codes, and `regcomp`, `regexec`, `regerror`, and `regfree`.

## Important APIs/Data Structures
Important declarations include functions `regcomp`, `regerror`, `regexec`, `regfree`; structs `re_guts`; typedefs `regex_t`, `regmatch_t`, `regoff_t`, `size_t`; and macros/constants `REG_BASIC`, `REG_EXTENDED`, `REG_ICASE`, `REG_NOSUB`, `REG_NEWLINE`, `REG_NOSPEC`, `REG_PEND`, `REG_DUMP`, `REG_POSIX`, `REG_ENOSYS`, `REG_NOMATCH`, `REG_BADPAT`, `REG_ECOLLATE`, `REG_ECTYPE`, `REG_EESCAPE`, `REG_ESUBREG`, `REG_EBRACK`, `REG_EPAREN`, and 17 more. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_REGEX_H_` guard; then imports `sys/cdefs.h`, `sys/_types.h` before exposing local declarations; conditional blocks gate declarations on `_REGEX_H_`, `_SIZE_T_DECLARED`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`, `sys/_types.h`.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
