# Research: sources/uclibc-ng/libc/misc/regex/regex.c

## Purpose

`regex.c is the single build-facing translation unit for the uClibc-ng regex implementation. It configures feature macros for the uClibc environment`, `includes the public regex header and internal regex definitions`, `and then textually includes the implementation files regex_internal.c`, `regcomp.c`, `and regexec.c`.

## Important APIs and Data Structures

This file does not define its own runtime data structures. Its important API role is to expose the combined definitions from the included files as one object:

- POSIX APIs from `regcomp.c and regexec.c`, `including regcomp`, `regexec`, `regerror`, `and regfree`.
- GNU regex APIs such as `re_compile_pattern`, `re_compile_fastmap`, `re_set_syntax`, `re_match`, `re_search`, `re_match_2`, `and re_search_2`.
- BSD compatibility APIs `re_comp` and `re_exec` under the uClibc configuration.
- Internal structures from `regex_internal.h`, `including re_dfa_t`, `re_dfastate_t`, `re_string_t`, `re_node_set`, `re_token_t`, and match-context structures.

## Control Flow

Compilation begins by including `<features.h>`. When `__UCLIBC__` is defined, the file sets `_REGEX_RE_COMP`, language and codeset feature macros, standard C headers, locale macros, and wide-character support macros according to uClibc configuration. If `__UCLIBC_HAS_WCHAR__` is enabled, it enables `RE_ENABLE_I18N`, includes wide-character headers, and maps glibc-internal wide helpers such as `__wcrtomb` and `__btowc` to standard C functions.

The file rejects C++ compilation, includes `<limits.h>` before `<regex.h>` so `RE_DUP_MAX` handling follows the regex header contract, then includes `regex_internal.h`. Finally, it includes the implementation files in dependency order: shared internals first, compiler second, executor third.

## Dependencies

`regex.c depends on uClibc configuration macros such as __UCLIBC__`, `__UCLIBC_HAS_WCHAR__`, `and __UCLIBC_HAS_LOCALE__`. It includes standard headers for booleans, fixed-width integers, string handling, allocation, ctype, locale, wchar, and wctype support as needed.

The implementation inclusion order is a hard dependency. `regex_internal.h` declares internal structures and static prototypes. `regex_internal.c` defines helper functions used by both compile and execute code. `regcomp.c` builds compiled automata. `regexec.c` executes those automata and references compile-side APIs such as `re_compile_fastmap` and BSD compile buffer state.

## Integration Points

- Build integration is through `sources/uclibc-ng/libc/misc/regex/Makefile.in`, where `CSRC-y := regex.c`; the other implementation files are included textually rather than compiled separately.
- Feature integration is centralized here: toggling wide-character or locale support changes which branches of `regex_internal.h`, `regex_internal.c`, `regcomp.c`, `and regexec.c` compile.
- Public ABI integration happens because all POSIX/GNU/BSD symbols emitted by included files are emitted from this one object file.
- Internal static functions can be shared across the included implementation files because textual inclusion places them in the same translation unit.

## Risks

- The textual-include architecture means include order is part of correctness. Reordering implementation includes can break static helper visibility or undeclared dependencies.
- Feature macro definitions in this file determine large sections of behavior. A missing or inconsistent macro can silently compile out I18N or locale behavior.
- Because multiple `.c` files are included into one object, compiling `regcomp.c` or `regex_internal.c` separately would produce a different and likely broken build model.
- The C++ guard is explicit; any build system accidentally using a C++ compiler will fail immediately.
- Macro aliases for wide-character functions assume standard-library semantics match the expected glibc-internal helper semantics closely enough for uClibc.

## Test and Build Signals

- Build signal: `Makefile.in` compiles `regex.c` only, and includes the object in libc when `UCLIBC_HAS_REGEX` is enabled.
- Preprocessor signal: builds with and without `__UCLIBC_HAS_WCHAR__` should be tested because this file controls `RE_ENABLE_I18N`.
- Preprocessor signal: builds with and without `__UCLIBC_HAS_LOCALE__` should be tested because locale headers and codeset detection affect `init_dfa` and string normalization.
- API smoke tests should link against the resulting libc object and call POSIX, GNU, and BSD regex functions to ensure all symbols are emitted correctly from the aggregate translation unit.
