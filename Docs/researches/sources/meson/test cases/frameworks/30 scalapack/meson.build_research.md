# Research: sources/meson/test cases/frameworks/30 scalapack/meson.build

## Purpose
Defines a framework dependency integration test for `30 scalapack`. project name `test scalapack`. target fixture(s) `scalapack_c`, `scalapack_fortran`.

## Important APIs/Data Structures
Meson call surface: `project`, `dependency`, `found`, `error`, `executable`, `test`, `add_languages`. Local variables/data objects: `mpi_c`, `scalapack`, `c_exe`, `mpi_f`, `f_exe`. Declared target name(s): `scalapack_c`, `scalapack_fortran`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `mpi`, `scalapack`, module imports none visible, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `scalapack_c`, `scalapack_fortran`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST: MPI library not available`, `MESON_SKIP_TEST: scalapack library not available`, `MESON_SKIP_TEST: MPI Fortran library not available`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `mpi`, `scalapack`.

## Integration Points
Integrates with the Meson test suite as the build definition for `30 scalapack` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `scalapack_c`, `scalapack_fortran` and registered test(s) `scalapack_c`, `scalapack_fortran`.
