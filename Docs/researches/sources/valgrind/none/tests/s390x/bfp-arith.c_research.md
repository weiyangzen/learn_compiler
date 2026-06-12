# Research: sources/valgrind/none/tests/s390x/bfp-arith.c

**Purpose:** This file tests condition-code setting for s390x binary floating-point add and subtract instructions across 32-bit, 64-bit, and 128-bit BFP values.

**Important APIs/data structures:** The global `volatile int cc` stores the extracted condition code. `TEST_INSN` executes a supplied BFP arithmetic mnemonic, extracts the condition code, and prints operands plus `cc`. Wrappers include `aebr`, `adbr`, `axbr`, `sebr`, `sdbr`, and `sxbr`.

**Control flow:** `main()` asserts `sizeof(long double) == 16`, prints sections for each width and operation, and calls wrapper functions with zero-result, negative-result, positive-result, and NaN cases.

**Dependencies:** It depends on `<math.h>` for `NAN`, `<assert.h>` for the 128-bit long-double precondition, and s390x floating-point inline assembly.

**Integration points:** `Makefile.am` includes this test only when 128-bit `long double` support is available or when using Clang. It complements `bfp-emit.pl`, which covers instruction emission but not arithmetic condition-code semantics.

**Risks:** Long-double width is a hard runtime assertion and may exclude platforms. NaN formatting and condition-code behavior are architecture-sensitive. The test does not cover multiply or square root; the source comment says those are covered elsewhere.

**Test/build signals:** Successful execution prints deterministic condition-code traces for all add/sub cases. Build/run failure can indicate missing 128-bit BFP support, unsupported mnemonics, or Valgrind condition-code regression.
