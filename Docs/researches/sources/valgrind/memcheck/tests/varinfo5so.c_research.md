# Research: sources/valgrind/memcheck/tests/varinfo5so.c

## Purpose

`varinfo5so.c` concatenates the varinfo1 through varinfo4 scenarios into a shared-object-oriented implementation and adds an inline-function test. It checks Memcheck variable-location reporting for non-zero-biased ELF objects and for values passed through always-inlined call chains.

## Important APIs/Data Structures

- `croak(void *aV)` is noinline and generates one undefined-byte definedness-check failure.
- `varinfo1_main()` tests heap, globals, arrays, and a local variable.
- `foo2()`/`varinfo2_main()` test nested scopes with repeated `var` names.
- `foo3()`, `bar3()`, and `varinfo3_main()` test static/nonstatic global and local arrays.
- `XX`, `Str`, `blah4()`, and `varinfo4_main()` test nested aggregate member descriptions.
- `varinfo5_main()` runs all four varinfo scenarios and `inlinetest()`.
- `fun_a`, `fun_b`, and `fun_c` are `always_inline`; `fun_c` calls `croak(&argc)`.

## Control Flow

`varinfo5_main()` sequentially calls `varinfo1_main`, `varinfo2_main`, `varinfo3_main`, `varinfo4_main`, and `inlinetest`. Each of the first four functions mirrors the corresponding standalone varinfo file but uses noinline annotations to keep frames stable in the shared object. `varinfo4_main()` prints the `blah4(3,7)` result to stderr. `inlinetest()` initializes `i = 1`, passes its address to `fun_a`, which inlines through `fun_b` and `fun_c`; `fun_c` then calls `croak(&argc)` on an inlined argument location.

## Dependencies

The file uses standard I/O, allocation, assert, string/memory APIs, and `memcheck/memcheck.h`. It depends on debug info for a shared object, ELF load bias handling, compiler support for `__attribute__((noinline))` and `always_inline`, and linkage to `varinfo5.c`.

## Integration Points

This is the implementation side of the `varinfo5` executable/shared-object test pair. It integrates with Memcheck's variable-info resolver across shared-object address ranges and inlined-subroutine debug information. It reuses the same diagnostic mechanism as varinfo1-4 so expected outputs can compare zero-biased and non-zero-biased behavior.

## Risks

Debug-info representation for inlined functions varies significantly across compilers and optimization levels; the `always_inline` attributes request but do not fully standardize emitted inline call-site metadata. Shared-object build mode is essential to the test purpose. Static variables and local-static suffixes can still be compiler-dependent, requiring filters similar to standalone varinfo3. ABI differences affect nested `Str` layout and expected member offsets.

## Test/Build Signals

Successful build should produce a linkable provider of `varinfo5_main`. Runtime under Memcheck should emit the intentional diagnostics from all varinfo1-4 scenarios plus one from the inlined argument path, and should print `answer is 0` to stderr from `varinfo4_main()`. Correct reports should name variables and fields despite the shared-object load bias.
