# Research: sources/valgrind/none/tests/s390x/bfp-compare.c

**Purpose:** This file tests s390x BFP compare and compare-and-signal instructions for 32-bit, 64-bit, and 128-bit operands, including infinities, NaNs, signed NaNs, and signed zeros.

**Important APIs/data structures:** `cmp_result_str[]` maps condition-code values to printable comparison symbols. `TEST_CxB` executes a compare instruction and prints the relation. Wrapper functions cover register-register and register-memory forms: `cebr`, `ceb`, `cdbr`, `cdb`, `cxbr`, `kebr`, `keb`, `kdbr`, `kdb`, and `kxbr`.

**Control flow:** `main()` asserts 16-byte `long double` and calls `do_compare()` for equal, less/greater, infinities, NaNs, and zero-sign cases. `do_compare()` casts the same float pair through all supported widths and instruction forms.

**Dependencies:** It depends on `<math.h>` for `NAN`/`INFINITY`, `<assert.h>`, and s390x inline assembly constraints for floating registers and memory operands.

**Integration points:** This test is conditionally built by `Makefile.am` with long-double support. It verifies compare condition-code semantics beyond the one-to-one instruction emission checked by `bfp-emit.pl`.

**Risks:** NaN payload/sign handling and formatted output can be compiler/libc sensitive. The 128-bit tests require a true 16-byte `long double`. The `cmp_result_str` assumes condition-code values map directly to `==`, `<`, `>`, and unordered.

**Test/build signals:** Passing output lists stable comparison relations for all cases. Failures appear as build/assembler errors, assertion failure for long double width, or stdout diffs in compare results.
