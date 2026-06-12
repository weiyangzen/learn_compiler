# Research: sources/valgrind/memcheck/tests/varinfo2.c

## Purpose

`varinfo2.c` tests Memcheck variable-location reporting for nested scopes that reuse the same variable name. It ensures reports distinguish an outer integer `var`, an inner character array `var`, and an innermost anonymous-struct `var`.

## Important APIs/Data Structures

- `croak(void *aV)` injects an undefined byte at an address and calls `VALGRIND_CHECK_MEM_IS_DEFINED`.
- `foo()` contains nested declarations all named `var`: an `int`, a `char[10]`, and a struct with `double foo` and `float bar`.
- `main()` calls `foo()`.

## Control Flow

`foo()` initializes the outer `int var`, enters an inner block with `char var[10]`, writes to `var[6]`, and calls `croak(&var[7])`. It then enters another nested block with a struct named `var` and calls `croak(2 + (char *)&var.bar)` to target the `bar` member. After leaving the inner scopes, it calls `croak(1 + (char *)&var)` on the outer integer. The program exits after `foo()` returns.

## Dependencies

The file depends on standard headers, `memcheck/memcheck.h`, debug information, and Memcheck's ability to map addresses to scoped local variables.

## Integration Points

It integrates with expected-output filters that validate variable names and nested-scope resolution. The repeated identifier `var` is intentional and probes whether debug-info lookup selects the correct lexical scope and type/member path.

## Risks

Compiler optimization may merge, eliminate, or rename stack storage, weakening scope-specific varinfo. The struct-member target uses byte arithmetic into a `float`, so expected offsets depend on the compiler's layout for the anonymous struct. As in other varinfo tests, the undefined read is intentional and should not be "fixed."

## Test/Build Signals

The binary should be built with debug info. Under Memcheck, three intentional definedness-check failures should describe the inner array element, struct member offset, and outer integer location distinctly. Normal process exit should be zero after the diagnostics.
