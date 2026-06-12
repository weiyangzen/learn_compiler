# Research: sources/valgrind/none/tests/s390x/clst.c

**Purpose:** This file tests s390x `clst` compare-logical-string behavior with sentinel termination and reports final string pointers plus condition code.

**Important APIs/data structures:** `clst_t` stores resulting `str1`, `str2`, and `cc`. `do_clst()` binds the sentinel to register 0 and string pointers to registers 2 and 4, executes `clst` in a `jo` loop, and returns updated state. `clst()` is the formatted test wrapper.

**Control flow:** `main()` compares lower, higher, equal, prefix-length, and sentinel-early-equal string pairs. For each, `clst()` prints inputs, sentinel details, final string positions, and condition code.

**Dependencies:** It includes `test.h` for `get_cc()`, `<ctype.h>` for printable sentinel display, and s390x inline assembly.

**Integration points:** It complements length-based string compare tests by validating sentinel-terminated string comparison under Valgrind.

**Risks:** Printing `res.str1` and `res.str2` assumes the updated pointers still refer to NUL-terminated substrings. Sentinel behavior can make strings compare equal before visible differences. The `jo` loop must terminate correctly.

**Test/build signals:** Passing output shows deterministic final substrings and condition codes. Failures appear as stdout diffs, bad condition codes, or nontermination/crashes from incorrect `clst` emulation.
