# Research: sources/valgrind/none/tests/s390x/bfp-muldiv.c

**Purpose:** This file tests s390x BFP multiply-and-add, multiply-and-subtract, and division operand ordering for 32-bit, 64-bit, and division-only 128-bit BFP operations.

**Important APIs/data structures:** Wrapper functions `maebr`, `madbr`, `msebr`, and `msdbr` execute ternary multiply-add/subtract instructions. Static wrappers `debr`, `ddbr`, and `dxbr` execute division. There are no custom structs.

**Control flow:** `main()` asserts 16-byte `long double`, runs one 32-bit and one 64-bit multiply-add case, one 32-bit and one 64-bit multiply-subtract case, and then division cases for float, double, and long double.

**Dependencies:** It includes `<assert.h>` and `<stdio.h>` and uses s390x floating-point inline assembly. The source comment notes no 128-bit multiply-add/subtract instructions are tested because those forms do not exist.

**Integration points:** Registered as `bfp-muldiv` in the s390x instruction suite, it checks operand ordering not proven by simple instruction-emission tests.

**Risks:** The printed expression in multiply-subtract wrappers says `%f * %f - %f` while the instruction starts with `r1 = v1`, so edits must preserve the intended architecture operand interpretation. The test has few numeric cases and is focused on ordering regressions.

**Test/build signals:** Passing output shows expected arithmetic results for multiply-add/subtract and `10 / 2` division cases. Failures appear as stdout mismatches or unsupported BFP mnemonics.
