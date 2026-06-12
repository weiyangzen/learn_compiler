# Research: sources/valgrind/memcheck/tests/vbit-test/Makefile.am

## Purpose

`vbit-test/Makefile.am` defines the Automake build rules for Memcheck's V-bit propagation tester. It builds the `vbit-test` helper program, and conditionally a secondary-platform `vbit-test-sec`, from a shared set of C sources that model and verify undefinedness propagation through VEX IR operations.

The file also packages the `.vgtest` driver files used by the Valgrind test harness.

## Important APIs/Data Structures

- `EXTRA_DIST` includes `vbit-test.vgtest` and `vbit-test-sec.vgtest`, ensuring the test descriptors are distributed.
- `noinst_HEADERS` lists `vtest.h` and `vbits.h`, the local headers for test metadata and V-bit helpers.
- `noinst_PROGRAMS` starts with `vbit-test`; `vbit-test-sec` is appended when `VGCONF_HAVE_PLATFORM_SEC` is true.
- `SOURCES` centralizes the implementation files: `main.c`, `unary.c`, `binary.c`, `ternary.c`, `qernary.c`, `util.c`, `vbits.c`, `irops.c`, and `valgrind.c`.
- Per-target variables (`vbit_test_SOURCES`, `vbit_test_CPPFLAGS`, `vbit_test_CFLAGS`, `vbit_test_DEPENDENCIES`, `vbit_test_LDADD`, `vbit_test_LDFLAGS`) configure the primary build. Matching `vbit_test_sec_*` variables configure the secondary build.

## Control Flow

Automake includes `$(top_srcdir)/Makefile.all.am`, declares distribution files and headers, then defines the primary test target. If a secondary platform is configured, the same source list is reused to build `vbit-test-sec` with secondary compiler/linker flags.

The primary target includes Valgrind top-level headers, Memcheck headers, and VEX public headers, compiles with `$(AM_CFLAGS_PRI) -fhosted`, and links against the primary platform's `libvex-@VGCONF_ARCH_PRI@-@VGCONF_OS@.a`. The secondary target uses `$(AM_CPPFLAGS_SEC)`, platform-specific secondary flags, and links against the secondary `libvex` archive plus any platform-specific tool link additions.

Darwin/x86 linker handling is split by platform configuration. With no secondary platform, the primary target receives `-Wl,-read_only_relocs -Wl,suppress` when the configured platforms include x86 Darwin. With a secondary platform, those flags are added to `vbit-test-sec`, because the comments state the primary must be amd64 Darwin and the secondary x86 Darwin in that case.

## Dependencies

- The rules depend on Valgrind's generated configuration substitutions such as `@VGCONF_ARCH_PRI@`, `@VGCONF_ARCH_SEC@`, `@VGCONF_OS@`, and `@VGCONF_PLATFORM_SEC_CAPS@`.
- Both targets depend on a built static VEX library under `$(top_builddir)/VEX/`.
- Include paths depend on `include`, `memcheck`, and `VEX/pub` under `$(top_srcdir)`.
- Optional UBSan runtime flags are injected through `@LIB_UBSAN@`.
- Secondary builds also depend on `$(TOOL_LDADD_@VGCONF_PLATFORM_SEC_CAPS@)` and related platform-specific flags.

## Integration Points

- This Makefile connects the vbit-test C sources to Valgrind's multi-platform build system.
- The generated programs are not installed; they are internal test helpers consumed by Valgrind's regression harness via the `.vgtest` files.
- `binary.c` and sibling operation-category files depend on VEX IR operation metadata and the support code provided by `irops.c`, `vbits.c`, `util.c`, and `valgrind.c`.
- Darwin dSYM generation is integrated through `noinst_DSYMS = $(noinst_PROGRAMS)` when `VGCONF_OS_IS_DARWIN` is true.

## Risks

- The primary and secondary targets share exactly the same source list, so any source requiring platform-specific treatment must be handled through flags or preprocessor conditionals elsewhere.
- Incorrect `libvex` archive naming or architecture substitutions will break linking.
- The x86 Darwin read-only relocation flags are conditional and easy to regress if platform assumptions change.
- Omitting VEX or Memcheck include paths would produce compile failures across most sources.

## Test/Build Signals

- A successful Automake build produces `vbit-test`; configurations with a secondary platform also produce `vbit-test-sec`.
- Link success against the correct `libvex` archive is the main build-level signal.
- The `.vgtest` files are expected to drive execution in the Valgrind test suite, where pass/fail depends on the helper program completing its generated V-bit propagation checks.
