# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/Makefile

## Purpose
This Makefile orchestrates the generated GMP compatibility test harness. It builds comparable shared objects for real GMP and imath wrappers, generates Python wrappers and random tests, and runs the comparison test script.

## Important APIs and Data Structures
Targets include `runtest`, `gmp_test.c`, `imath_test.c`, `gmp_test.so`, `imath_test.so`, `wrappers.py`, `random.tests`, and `clean`. Variables include `CFLAGS += -fPIC -I$(IMATH_DIR)` and `IMATH_DIR = ../..`.

## Control Flow
The default `runtest` target depends on both shared objects plus generated wrappers and test data, then runs `./runtest $(TESTS)`. Source generation calls `./genctest.py gmp` and `./genctest.py imath`. Shared objects are linked against `-lgmp` for GMP and `-L$(IMATH_DIR) -limath` for imath. `clean` removes generated C, shared libraries, objects, wrappers, caches, and pyc files.

## Dependencies
It depends on `genctest.py`, `genpytest.py`, `gendata.py`, `gmpapi.py`, custom C snippets, a C compiler, GMP development libraries, and a built imath library in `IMATH_DIR`.

## Integration Points
This is the build glue connecting `gmp_compat.c`/`gmp_compat.h` to generated side-by-side tests. `gendata.py` creates test vectors, `genctest.py` creates C entry points, and `runtest` compares outputs.

## Risks
The Makefile assumes executable Python scripts and shell environment support. It links against `-limath`, so stale or missing local library builds can make tests fail independently of generated code. `$(TESTS)` is optional and externally supplied.

## Test and Build Signals
Successful execution of `make runtest` should generate artifacts, build both `.so` files, create `random.tests`, and run the comparison harness without mismatches.
