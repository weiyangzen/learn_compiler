# Research: sources/valgrind/none/tests/ppc64/Makefile.am

## Purpose

`Makefile.am` is the Automake manifest for Valgrind's `none/tests/ppc64` test directory. It declares the ppc64 instruction-test programs, expected-output artifacts, helper headers, stderr filter script, architecture-gated tests, compiler flags, and math-library link dependencies used by the test harness.

## Important APIs and Data Structures

- `dist_noinst_SCRIPTS` installs `filter_stderr` into the distribution as a non-installed helper script.
- `noinst_HEADERS` exposes `ppc64_helpers.h`, `isa_3_1_helpers.h`, and `isa_3_1_register_defines.h` to local test builds.
- `EXTRA_DIST` enumerates `.vgtest`, `.stdout.exp`, `.stderr.exp`, endian-specific expected outputs, and `opcodes.h` so generated distributions contain harness metadata as well as sources.
- `check_PROGRAMS` is the central list of test executables built for `make check`, including `allexec`, `jm-insns`, `data-cache-instructions`, `power6_bcmp`, ISA-level tests, and selected ppc64 edge-case tests.
- Per-program variables such as `jm_insns_CFLAGS`, `test_isa_3_1_RT_CFLAGS`, and `test_dfp*_LDADD` encode CPU, ISA, vector, DFP, HTM, and linker requirements.

## Control Flow

The file first includes the shared tool-test Automake rules, then declares distributed scripts, headers, expected outputs, and programs. Conditional Automake blocks derive feature flags from configure-time probes: AltiVec, VSX, DFP, ISA 2.06, ISA 2.07, HTM, ISA 3.0, and ISA 3.1 each get compile flags and preprocessor defines only when supported. A separate endian/platform conditional adds `lsw` and `ldst_multiple` only for ppc64 big-endian Linux because those string/multiple load-store instructions are documented here as big-endian-only test cases.

After feature setup, the manifest assigns per-test `CFLAGS`, usually layering `$(AM_CFLAGS)`, `@FLAG_M64@`, warnings, `-mregnames`, and a CPU selector such as `-mcpu=power8`, `-mcpu=power9`, or `-mcpu=power10`. The pc-relative ISA 3.1 relocation tests also receive fixed text and bss linker addresses. The file ends with `LDADD` entries for tests requiring `libm`.

## Dependencies

This file depends on `$(top_srcdir)/Makefile.tool-tests.am`, configure substitutions such as `@FLAG_M64@` and `@FLAG_W_NO_NONNULL@`, and Automake conditionals including `VGCONF_PLATFORMS_INCLUDE_PPC64BE_LINUX`, `HAS_ALTIVEC`, `HAS_VSX`, `HAS_DFP`, `HAS_ISA_2_06`, `HAS_ISA_2_07`, `SUPPORTS_HTM`, `HAS_ISA_3_00`, and `HAS_ISA_3_1`. It also depends on the named local C files, headers, `.vgtest` files, and expected-output files being present in the directory.

## Integration Points

The manifest is the bridge between the source-level ppc64 instruction tests and Valgrind's regression runner. `check_PROGRAMS` controls what is compiled, `EXTRA_DIST` controls what test metadata ships, and per-program source/flag variables ensure specialized tests are compiled with instruction support matching the instructions under test. The `filter_stderr` script is registered here so ppc64 test stderr can use the directory-local filtering path.

## Risks

The biggest risk is mismatching compile flags with instruction bodies: a test containing ISA 3.1, DFP, VSX, HTM, or AltiVec instructions must only be built with compatible compiler and target support. Endian gating is also important because `lsw` and `ldst_multiple` deliberately exercise instructions that this manifest limits to big-endian. The fixed linker addresses for pc-relative tests are fragile because changes to linker behavior or section layout can alter the assumptions those tests encode. Expected-output variants must stay aligned with endian and ISA-level output differences.

## Test/Build Signals

Strong build signals are successful Automake generation, ppc64 `make check` compilation under the relevant feature conditionals, and correct inclusion of all `EXTRA_DIST` artifacts in distribution checks. Runtime signals are that each `check_PROGRAMS` entry can run under the Valgrind test harness with its matching `.vgtest` and expected output, and that optional tests are skipped or omitted when their configure feature is unavailable rather than failing at compile time.
