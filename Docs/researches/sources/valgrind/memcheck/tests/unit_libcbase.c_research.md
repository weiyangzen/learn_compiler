# Research: sources/valgrind/memcheck/tests/unit_libcbase.c

## Purpose

`unit_libcbase.c` is a standalone unit test for Valgrind's `m_libcbase.c` helper layer. It directly includes the implementation file and validates string equality macros, alignment and rounding macros, character classification, decimal/hex parsing helpers, `VG_(strtoll10)`, `VG_(strtoll16)`, and `VG_(log2)`.

## Important APIs/Data Structures

- `VG_(debugLog)` and `VG_(exit_now)` are local stubs so `m_libcbase.c` can link without pulling in larger core modules.
- `CHECK(x)` prints a source-line failure message without aborting.
- Test functions include `test_VG_STREQ`, `test_VG_STREQN`, `test_VG_IS_XYZ_ALIGNED`, `test_VG_ROUND_et_al`, `test_isspace`, `test_isdigit`, `test_is_dec_digit`, `test_is_hex_digit`, `test_strtoll_and_strtod`, `test_log2`, and `test_random`.
- `StrtollInputs` inside `test_strtoll_and_strtod` describes input string, expected numeric result, and expected end-pointer character.
- Platform page-size handling defines or initializes `VKI_PAGE_SIZE` for PPC, ARM64, MIPS, and nanoMIPS Linux cases where it is not a macro.

## Control Flow

`main()` initializes `VKI_PAGE_SIZE` on relevant MIPS targets, then runs tests in roughly the same order as `m_libcbase.c` and its public macros. Macro tests cover null-safe equality, prefix equality, fixed-size and word/page alignment, and round-up/round-down semantics. Character and digit helpers validate representative inputs. String-to-number tests compare Valgrind's decimal and hexadecimal conversion against expected fixtures and libc `strtoll`. `log2` tests powers of two and nearby non-powers. The file returns zero regardless of printed `CHECK` failures.

## Dependencies

The file includes standard assert/stdio/stdlib/stddef headers, Valgrind public tool basics and VKI headers, and directly includes `m_libcbase.c`. It also uses libc `strtoll` for cross-checking. Architecture macros determine how `VKI_PAGE_SIZE` is supplied.

## Integration Points

This test bypasses normal Valgrind linking by embedding `m_libcbase.c`, making it useful as a focused unit executable in the Memcheck test tree. The stubs provide only the pieces of core infrastructure needed by the implementation under test.

## Risks

Because `CHECK` only prints failures and does not change the exit status, a harness must inspect stderr to catch regressions. Directly including `m_libcbase.c` can be fragile if that implementation gains new dependencies on core services not stubbed here. Page-size assumptions vary by architecture, and only selected platforms are handled explicitly. `VG_(strtod)` and several string/memory helper sections are marked TODO, so coverage is partial.

## Test/Build Signals

Successful build requires Valgrind internal headers and a compatible compile context for `m_libcbase.c`. A clean run should emit no `failure: <file>:<line>` lines. Build failures often indicate new unstubbed dependencies in `m_libcbase.c`; runtime failure lines identify exact assertions that no longer match expected helper semantics.
