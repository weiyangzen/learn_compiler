# Research: sources/valgrind/memcheck/tests/varinforestrict.c

## Purpose

`varinforestrict.c` is a focused Memcheck regression test for C99 `restrict`-qualified pointer types in debug information. Its comments reference GCC bug 59051 and KDE/Valgrind bug 336619: once compilers emit `DW_TAG_restrict_type`, Valgrind's `--read-var-info=yes` path must handle that debug-info type without crashing or producing a serious reader error.

The program intentionally creates an undefined-value report on the stack slot for a `restrict` pointer parameter, so Memcheck has to read the variable's debug-info type while describing the bad address.

## Important APIs/Data Structures

- `croak(void *aV)` is the Memcheck trigger. It reads the byte at `aV`, overwrites it with an uninitialised byte from `malloc(1)`, calls `VALGRIND_CHECK_MEM_IS_DEFINED(a, 1)`, restores the original byte, and frees the temporary allocation.
- `bad_restrict_ptr(void * restrict bad_ptr)` is the debug-info target. It passes the address of its `restrict` pointer parameter to `croak`.
- `cpy(char * restrict s1, const char * restrict s2, size_t n)` is a minimal `restrict`-qualified copy routine. It exercises `restrict` on both destination and source pointer parameters and returns the original destination.
- `main` allocates and frees two small heap buffers and prints a deterministic greeting.

## Control Flow

`main` computes the length of `"World"`, allocates `earth`, copies the string with `cpy`, prints `Hello World` to `stderr`, and frees `earth`. It then allocates a 16-byte block, passes the pointer to `bad_restrict_ptr`, and frees it.

Inside `bad_restrict_ptr`, the address of the local parameter `bad_ptr` is cast to `void *` and passed to `croak`. `croak` makes one byte at that stack address undefined, asks Memcheck whether the byte is defined, and restores the saved value. This forces Memcheck to diagnose an undefined byte associated with a `restrict`-qualified pointer variable.

## Dependencies

- Standard headers: `assert.h`, `stdlib.h`, `stdio.h`, and `string.h`.
- `memcheck/memcheck.h` supplies `VALGRIND_CHECK_MEM_IS_DEFINED`.
- The test depends on a C99-capable compiler because it uses the `restrict` qualifier.
- For full coverage of the intended bug, the compiler must emit debug info containing a restrict type for the relevant parameters.

## Integration Points

- This is a Memcheck variable-info test and should be built with debug information, then run under Valgrind with variable-info reading enabled.
- It integrates with Valgrind's DWARF reader through `bad_ptr` and `cpy` parameter metadata, especially any `DW_TAG_restrict_type` records.
- The `Hello World` output is a simple sanity signal that the `restrict` copy path executed before the deliberate Memcheck diagnostic.

## Risks

- If the compiler omits or represents `restrict` debug info differently, the test may not exercise the exact historical crash path.
- `croak` intentionally reads from uninitialised heap memory and copies that byte into a stack variable slot; this is only meaningful in the Memcheck test context.
- Optimisation could inline or optimise away locals unless the test is built with suitable flags for debug-info regression coverage.
- The test assumes `malloc` succeeds and asserts otherwise.

## Test/Build Signals

- A normal native execution should print `Hello World`, though the intentional undefined-byte manipulation is designed for Memcheck.
- Under Memcheck with `--read-var-info=yes`, the key success condition is that Valgrind reports the induced undefined-byte check without a serious debug-info reader error for `restrict` types.
- Build success requires C99 support and the Valgrind include path for `memcheck/memcheck.h`.
