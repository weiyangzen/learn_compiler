# Research: sources/valgrind/none/tests/riscv64/Makefile.am

## Purpose
This Automake fragment defines the RV64 none-tool instruction tests, their distributed expected-output metadata, and the architecture flags needed to build them.

## Important APIs/data structures
Key Automake variables include `dist_noinst_SCRIPTS`, `noinst_HEADERS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `AM_CCASFLAGS`, and `allexec_CFLAGS`.

## Control flow
Automake includes `Makefile.tool-tests.am`, distributes `filter_stderr`, exposes `testinst.h` as a non-installed header, lists `.stdout.exp` and `.vgtest` files, and builds `allexec`, `atomic`, `compressed`, `csr`, `float32`, `float64`, `integer`, and `muldiv` during `make check`.

## Dependencies
The fragment depends on top-level Valgrind make infrastructure and configure substitutions such as `@FLAG_M64@` and `@FLAG_W_NO_NONNULL@`.

## Integration points
It is the build-system entry point connecting the RV64 C instruction tests to the regression harness and expected outputs.

## Risks
Missing files in `EXTRA_DIST` can break release tarballs; missing programs in `check_PROGRAMS` can silently skip coverage. Incorrect `@FLAG_M64@` handling would build for the wrong ABI.

## Test/build signals
Successful `make check` should compile all listed programs and run their `.vgtest` definitions. Build failures point to toolchain, flag, or distribution-list drift.
