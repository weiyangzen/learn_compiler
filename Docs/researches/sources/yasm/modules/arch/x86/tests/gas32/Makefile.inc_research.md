# Research: sources/yasm/modules/arch/x86/tests/gas32/Makefile.inc

## Purpose
This include file registers the x86 architecture regression assets with the automake test distribution. It keeps the test driver, assembly inputs, expected hexadecimal outputs, and expected diagnostics available for source and distribution builds.

## Important APIs/Data Structures
The main build variables are `TESTS` and `EXTRA_DIST`. `TESTS` adds the executable shell harnesses, while `EXTRA_DIST` lists assembly sources plus companion `.hex`, `.errwarn`, script, Python, and C helper files. This file lists 21 distributed entries, including 10 expected-output files and 0 expected-warning/error files.

## Control Flow
Automake includes this fragment while building the Yasm test suite. The shell harness listed in `TESTS` is run by `make check`; each distributed source is then available to the shared `out_test.sh` comparison logic.

## Dependencies
The file depends on the x86 test harness scripts in this directory tree and on the companion expected-output files named in `EXTRA_DIST`. It also depends on automake semantics for appending to `TESTS` and `EXTRA_DIST`.

## Integration Points
This is the packaging and test-discovery bridge between the x86 assembler regression inputs and the project-wide test runner. Missing entries here can leave a test file out of release tarballs even if the file exists in the source tree.

## Risks
The highest risk is drift between assembly inputs and their `.hex` or `.errwarn` companions. A source not listed in `EXTRA_DIST` may pass locally but disappear from generated distributions. A harness omitted from `TESTS` will not run during standard test execution.

## Test/Build Signals
Expected signals are `make check` invoking TESTS += modules/arch/x86/tests/gas32/x86_gas32_test.sh and distribution checks finding all listed assets. Build failures typically surface as missing test files, stale expected bytes, or unexpected diagnostics.
