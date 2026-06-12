# Research: sources/newlib-cygwin/newlib/libc/sys/or1k/or1k-asm.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 84 lines / 3162 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `OR1K_ASM_H`
- `OR1K_INST(...)` = `__VA_ARGS__`
- `OR1K_DELAYED(a, b)` = `a; b`
- `OR1K_DELAYED_NOP(a)` = `a`
- `OR1K_DELAYED(a, b)` = `b; a`
- `OR1K_DELAYED_NOP(a)` = `a; l.nop`
- `OR1K_DELAYED(a, b)` = `a; b; l.nop`
- `OR1K_DELAYED_NOP(a)` = `a; l.nop`
- `LOAD_SYMBOL_2_GPR(gpr,symbol)` = `\`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
The file has no C preprocessor include dependencies visible in the listed source.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
