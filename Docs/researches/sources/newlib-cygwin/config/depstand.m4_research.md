# Research: sources/newlib-cygwin/config/depstand.m4

## Purpose
`config/depstand.m4` provides standalone Automake-style compiler dependency detection for projects that require accurate `.Po` dependency files under GNU make.

## Important APIs/data structures
Macros are `ZW_PROG_COMPILER_DEPENDENCIES`, `AM_SET_DEPDIR`, and `ZW_CREATE_DEPDIR`. Important variables include `depcc`, `am_depcomp`, `am_compiler_list`, `am_cv_$1_dependencies_compiler_type`, `$1DEPMODE`, and `DEPDIR`.

## Control flow
The dependency macro copies `depcomp` into a temporary directory, creates a source with several included headers, iterates candidate dependency modes, invokes the compiler through `depcomp`, verifies generated `.Po` content and make usability, rejects modes with unsupported-option diagnostics, and errors if no usable style exists.

## Dependencies
It depends on Autoconf, `depcomp` in `$ac_aux_dir`, a compiler variable such as `CC` or `CXX`, GNU make, shell utilities, `grep`, `sed`, `cp`, and `mkinstalldirs`.

## Integration points
Generated configure scripts use it to set per-language `DEPMODE` variables and create the dependency directory at `config.status` time.

## Risks
The probe intentionally ignores `--disable-dependency-checking`; builds fail if detection fails. Compiler warning text heuristics can misclassify unusual compilers.

## Test/build signals
Configure should report `dependency style of ...` with a non-`none` mode. Generated makefiles should place dependency files under `.deps` or `_deps` depending on leading-dot support.
