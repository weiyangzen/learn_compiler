# Research: sources/meson/mesonbuild/compilers/fortran.py

## Purpose

This file implements Meson's Fortran compiler abstraction and vendor-specific subclasses. It provides Fortran sanity code, module handling, feature probes, cross-compile integer/size checks, language standard options, warning levels, OpenMP flags, stdlib link flags, and compiler-family overrides for GNU, Elbrus, G95, Sun, Intel, PGI/NVIDIA HPC, Flang, Open64, and NAG.

## Important APIs/Data Structures

`FortranCompiler` extends `CLikeCompiler` and `Compiler`, setting `language = 'fortran'`. Important methods include `_sanity_check_source_code()`, `get_module_incdir_args()`, `get_module_outdir_args()`, `module_name_to_filename()`, `find_library()`, `has_multi_arguments()`, `compute_int()`, `sizeof()`, and `output_is_64bit()`. Subclasses define ids, warning maps, standard options, module output syntax, OpenMP switches, stdlib-only link flags, and preprocessing/dependency-generation behavior.

## Control Flow

The base class handles shared Fortran checks by compiling or running generated Fortran programs. Native `compute_int()` and `sizeof()` run binaries and parse stdout; cross variants compile static-assert-like programs and binary-search values. Module filenames are derived from lowercase module names with special submodule rules for GCC/Intel/PGI/Flang. Subclasses first call `FortranCompiler.__init__()` and then initialize their mixin family, giving Meson a combined interface.

## Dependencies

The file imports option helpers, `mesonlib`, `Compiler`, `CompileCheckMode`, `ManyInOneLinkerOptionStyle`, C-like mixins, GNU/Intel/Clang/Elbrus/PGI mixins, and `LibType`. Type-only dependencies include `Environment`, `Dependency`, `DynamicLinker`, `MachineChoice`, and `BuildTarget`.

## Integration Points

`detect_fortran_compiler()` in `detect.py` instantiates these classes after banner detection. The classes integrate with coredata options through `get_options()` and `get_option_std_args()`, with dependency checks through `compiles()`, `links()`, `run()`, and `cached_run()`, and with build target generation through module include/output arguments and dependency generation arguments.

## Risks

Fortran module and submodule naming differs by compiler and is easy to regress. Cross-compile integer/size detection depends on compiler diagnostics and expression semantics. Some capabilities are intentionally absent, such as `has_function()`, and callers must use compile/link probes instead. LLVM Flang support contains version-sensitive runtime library behavior and disables unsupported visibility/dependency/color features.

## Test/Build Signals

Signals include the base sanity program compiling, module files appearing under the expected output directory, standard option translation matching the selected compiler, successful `compute_int()`/`sizeof()` probes, and correct linker/runtime flags for mixed-language targets that use Fortran libraries.
