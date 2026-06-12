# Research: sources/valgrind/none/tests/s390x/clcle.c

**Purpose:** This file tests s390x `clcle` compare-logical-long-extended behavior over short fixed buffers and large zero-initialized buffers.

**Important APIs/data structures:** Global buffers `b1` through `b4` hold short strings, and `longbuf` is a 17,000,000-byte static buffer for long comparisons. `clcle()` executes the instruction and updates address/length registers through pointer arguments.

**Control flow:** `main()` calls `multiplex()` for several length/pad combinations, then runs long-buffer comparisons with pad values 0, 128, and 255. `testrun()` prints condition code, remaining lengths, original lengths, and address deltas.

**Dependencies:** It includes stdio/stdlib and uses s390x inline assembly with fixed registers 2, 3, 4, 5, and 6, looping on `jo` until completion.

**Integration points:** It is an extended-string-instruction companion to `clc.c` and `clcl.c`, validating Valgrind's repeated-instruction and register-update behavior for large lengths.

**Risks:** The huge static buffer increases binary/data size. Address delta printing assumes no wraparound in unsigned long arithmetic. Pad is a `char`, so values 128 and 255 can be signed on some C implementations, though s390x test expectations are fixed.

**Test/build signals:** Passing output contains stable `cc`, length, and diff lines. Failures appear as stdout diffs, unexpected `jo` loop behavior, or crashes from register/update mistakes.
