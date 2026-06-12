# Research: sources/meson/mesonbuild/compilers/mixins/pgi.py

## Purpose

This file implements the PGI compiler mixin used by PGI and NVIDIA HPC style compilers. It defines warning levels, module include syntax, PIC/OpenMP/preprocess behavior, optimization/debug mapping, PCH handling for C++, path normalization, and thread defaults.

## Important APIs/Data Structures

`PGICompiler` sets `id = 'pgi'`, initializes `base_options` with `b_pch`, and defines warning levels around `-Minform=inform`. Important methods include `get_module_incdir_args()`, `gen_import_library_args()`, `get_pic_args()`, `openmp_flags()`, `get_preprocess_only_args()`, `get_preprocess_to_file_args()`, `get_optimization_args()`, `get_debug_args()`, `compute_parameters_with_absolute_paths()`, `get_pch_suffix()`, `get_pch_use_args()`, and `thread_flags()`.

## Control Flow

PIC returns `-fPIC` only on Linux. Preprocess-to-stdout uses `-E -P -o -`, while preprocess-to-file uses `-E -P`. PCH arguments are emitted only for C++ and point to the resolved header parent with `--pch`, `--pch_dir`, and an include path. Thread flags return empty because PGI is already threaded.

## Dependencies

The module depends on typing, `os`, `Path`, `clike_debug_args`, `clike_optimization_args`, and `OptionKey`. Type-only imports reference the base `Compiler`.

## Integration Points

Fortran PGI/NVIDIA HPC classes in `fortran.py` inherit this mixin, and C/C++ PGI/NVIDIA classes elsewhere can use the same behavior. `detect.py` creates PGI or NVIDIA HPC compiler objects from banner output and pairs them with PGI-style dynamic/static linkers.

## Risks

PIC is platform-specific and absent outside Linux. PCH support is C++-only, so C and Fortran callers get no PCH args. The mixin uses generic C-like optimization/debug maps, which must remain valid for PGI/NVIDIA command-line compatibility.

## Test/Build Signals

Signals include Linux-only `-fPIC`, `-mp` OpenMP flags, module include prefix `-module`, C++-only PCH args, no thread flags, and normalized `-I`/`-L` parameters relative to the build directory.
