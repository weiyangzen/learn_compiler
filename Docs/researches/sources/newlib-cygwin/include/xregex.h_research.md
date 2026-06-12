# Research: sources/newlib-cygwin/include/xregex.h

## Purpose
Wraps `xregex2.h` after renaming all public regex symbols to `x*` variants. This allows a private regex implementation to coexist with system regex symbols.

## Important APIs/Data Structures
Defines mappings such as `regcomp -> xregcomp`, `regexec -> xregexec`, `re_compile_pattern -> xre_compile_pattern`, `regoff_t -> xregoff_t`, plus BSD compatibility names `re_comp` and `re_exec`.

## Control Flow
The preprocessor rewrites symbol names before including `xregex2.h`; all declarations in the included header therefore expose renamed APIs.

## Dependencies
Directly includes `xregex2.h`. Consumers must include this wrapper instead of `xregex2.h` when they need namespace isolation.

## Integration Points
Used by tools bundling GNU regex while avoiding conflicts with libc `<regex.h>` or other regex libraries in the same process.

## Risks
Include ordering is critical. If a file includes normal regex headers first, type and symbol conflicts may occur. The macro renaming remains active after inclusion unless callers isolate it.

## Test/Build Signals
Compile tests should verify renamed symbols are emitted and unrenamed symbols are not referenced. Link tests should combine system regex and xregex users in one program.
