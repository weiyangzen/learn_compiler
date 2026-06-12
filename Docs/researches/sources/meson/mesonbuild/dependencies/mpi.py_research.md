# Research: sources/meson/mesonbuild/dependencies/mpi.py

## Purpose

`mpi.py` implements MPI dependency discovery for C, C++, and Fortran projects. It supports wrapper compiler config tools, OpenMPI pkg-config files, Microsoft MPI, and Intel MPI on Windows.

## Important APIs/Data Structures

- `mpi_factory()` builds ordered candidates based on language, platform, compiler family, and requested methods.
- `MPIConfigToolDependency` wraps `mpicc`, `mpicxx`, `mpifort`, Intel MPI wrapper names, and related tools.
- `_filter_compile_args()`, `_filter_link_args()`, and `_is_link_arg()` remove wrapper noise and retain only flags needed by Meson.
- `MSMPIDependency` and `IMPIDependency` are Windows-only `SystemDependency` implementations using environment variables and fixed SDK layouts.

## Control Flow

The factory validates the requested language, detects the actual compiler, and treats Intel compilers specially. For config-tool lookup, it starts with language-specific environment variables like `MPICC`, appends Intel wrapper names when relevant, then appends standard MPI wrapper names. On Windows it also adds system candidates for Microsoft MPI and Intel MPI. OpenMPI pkg-config candidates are added only for non-Intel compilers, because wrapper tools have priority and Intel MPI does not fit the OpenMPI pkg-config model.

`MPIConfigToolDependency` tries several wrapper query syntaxes: OpenMPI `--showme`, MPICH/Intel `-show-compile-info` and `-show-link-info`, older `-compile_info`/`-link_info`, and finally `-show`. The first working pair is filtered into compile and link args. Version detection probes `--showme:version`, then `-v`, with regex handling for OpenMPI, MPICH, and Intel MPI version formats.

`MSMPIDependency` reads `MSMPI_INC` and architecture-specific `MSMPI_LIB32` or `MSMPI_LIB64`, adds include directories, links `msmpi`, and adds `msmpifec` for Fortran. `IMPIDependency` reads `I_MPI_ROOT`, requires x86_64 Windows, chooses debug or release lib subdirectories, validates `mpi.h` and `impi.lib`, and optionally requires `impicxx.lib` for C++.

## Dependencies

The module depends on compiler detection, machine detection, environment variables, Meson's config-tool and pkg-config backends, `detect_cpu_family()`, subprocess execution, and regular expressions for version parsing.

## Integration Points

`packages['mpi']` registers the factory for Meson's dependency resolver. The wrapper config-tool path is the primary integration for Unix-like MPI installations, while Windows system classes integrate vendor SDK layouts. The resulting dependency exposes filtered compile and link arguments to targets without forcing users to compile through MPI wrapper compilers.

## Risks

MPI wrapper output is vendor-specific and noisy; filtering can drop needed flags or keep harmful flags for unusual wrappers. Intel compiler detection controls candidate order and pkg-config suppression. Windows detection relies on environment variables and architecture mapping from host compilers. C++ support in Intel MPI for Windows is conditional on `impicxx.lib`. Cross builds can be sensitive because wrapper tools may describe the build machine unless explicitly configured.

## Test/Build Signals

Tests should cover OpenMPI, MPICH, Intel MPI wrapper syntaxes, Intel oneAPI wrapper names, Fortran module include flags, Windows MSMPI environment layouts, Intel MPI debug/release directories, and pkg-config fallback for OpenMPI. Build signals include successful compilation of `mpi.h` users, Fortran module availability, and absence of noisy optimization or warning flags from wrapper output.
