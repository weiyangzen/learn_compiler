# Research: sources/valgrind/none/tests/amd64-darwin/Makefile.am

## Purpose
Defines AMD64 Darwin-specific Nulgrind tests and filters.

## Important APIs/Data Structures
Automake variables include `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, and architecture flags appended to `AM_CFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS`.

## Control Flow
The file includes `Makefile.tool-tests.am`, distributes `filter_stderr` and `filter_minimal`, lists expected `.vgtest` artifacts for `bug341419` and `cet_nops_gs`, builds those two test programs, and forces 64-bit compilation using `@FLAG_M64@`.

## Dependencies
Depends on Valgrind's tool-test build framework, configure-provided 64-bit compiler/assembler flags, Darwin AMD64 support, and the local filter scripts.

## Integration Points
Selected by the top-level Nulgrind tests when `VGCONF_PLATFORMS_INCLUDE_AMD64_DARWIN` is true. The tests exercise Darwin signal-context behavior and CET/NOP decoding under the `none` tool.

## Risks
The directory is platform-specific; build flags or expected outputs may not apply across Darwin releases. The test list is small, so each expected file must remain in sync with source output.

## Test/Build Signals
`make check` on AMD64 Darwin should compile `bug341419` and `cet_nops_gs`, then compare their filtered output with the distributed expectations.
