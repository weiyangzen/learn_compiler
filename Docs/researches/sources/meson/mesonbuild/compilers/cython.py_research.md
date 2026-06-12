# Research: sources/meson/mesonbuild/compilers/cython.py

## Purpose
`cython.py` implements Meson's Cython compiler abstraction. It treats Cython as a transpiler from `.pyx` to C or C++, defines Python version and output-language options, supports dependency-file generation for newer Cython versions, and customizes sanity checks to transpile and link through a C/C++ compiler.

## Important APIs/Data Structures
- `CythonCompiler` is the single compiler class, with `language = 'cython'` and `id = 'cython'`.
- `get_options()` registers `cython_version` choices `2`/`3` and `cython_language` choices `c`/`cpp`.
- `get_option_compile_args()` emits `-2` or `-3` and adds `--cplus` for C++ output.
- `_sanity_check_filenames()` returns a `.pyx` source, a transpiled `.c` or `.cpp` intermediate, and a shared-library-like output name.
- `_transpiled_sanity_check_compile_args()` adds Python dependency compile/link flags, PIC, shared-library link args, and allow-undefined link args.

## Control Flow
Normal compiler argument methods are small: Cython always gets `--fast-fail`, warnings-as-errors map to `-Werror`, output uses `-o`, and optimization/PIC are left to the downstream native compiler.

Sanity checking follows the transpiler path from the base `Compiler.sanity_check()`. Cython writes a simple `.pyx` function, invokes Cython with language/version options, then asks the selected C or C++ compiler to compile the generated source. The downstream compile step requires a matching Python dependency such as `python3`; if it cannot be found, sanity checking raises an environment error. The final sanity run is intentionally skipped because the check only verifies transpilation and linking.

Dependency generation returns `-M` only for Cython versions at or above 0.29.33. The depfile suffix is `dep`.

## Dependencies
- Shared `Compiler` base behavior and transpiler sanity-check hooks from `compilers.py`.
- Meson option classes, logging suppression, version comparison, and `EnvironmentException`.
- Runtime lookup of `find_external_dependency()` for `python2` or `python3`, depending on the configured Cython target version.
- A C or C++ compiler must already be available in `environment.coredata.compilers` for the generated source language.

## Integration Points
- The language suffix table in `compilers.py` maps `.pyx` to Cython, while Cython's `language` option determines whether the next compiler consumes generated C or C++.
- Generated build rules use `get_dependency_gen_args()` and `get_depfile_suffix()` when supported by the installed Cython version.
- Python dependency discovery integrates Cython sanity checks with Meson's normal external dependency framework.
- Downstream native compiler methods provide PIC, Python include/link args, shared library link flags, and allow-undefined behavior.

## Risks
- Cython is a transpiler, so successful Cython execution is not enough; missing Python development headers or missing downstream C/C++ compilers fail the sanity check later.
- The sanity check output name approximates platform shared library naming with `.dll` or `.so`; unusual platforms may need additional handling.
- `_run_sanity_check()` is a deliberate no-op, so runtime importability and module initialization issues are not caught here.
- Dependency generation is version-gated. Older Cython versions silently produce no depfile args, affecting incremental rebuild accuracy.
- Python 2 remains an exposed option even though many environments no longer provide a usable `python2` dependency.

## Test/Build Signals
- Configure tests should verify Cython transpilation to both C and C++ output modes.
- Sanity tests should cover success and failure paths for missing Python dependencies and missing downstream compilers.
- Version-gated tests should verify `-M` appears only for Cython 0.29.33 or newer.
- Build tests should confirm option propagation for Python version, `--cplus`, output naming, depfile suffixes, and downstream shared-library link arguments.
