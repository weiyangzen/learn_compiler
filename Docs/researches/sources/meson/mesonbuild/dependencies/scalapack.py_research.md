# Research: sources/meson/mesonbuild/dependencies/scalapack.py

## Purpose

`scalapack.py` implements ScaLAPACK dependency detection with special handling for Intel MKL pkg-config metadata. It chooses MKL-specific pkg-config candidates before generic ScaLAPACK pkg-config and CMake candidates.

## Important APIs/Data Structures

- `scalapack_factory()` builds candidates for MKL, `scalapack-openmpi`, `scalapack`, and CMake `Scalapack`.
- `MKLPkgConfigDependency` subclasses `PkgConfigDependency` and repairs MKL's pkg-config output.
- `__mklroot` stores resolved `MKLROOT` for prefix substitution and direct library insertion.

## Control Flow

The factory inspects `static` kwargs or the global `prefer_static` option. It chooses `mkl-static-lp64-iomp` for static preference and `mkl-dynamic-lp64-iomp` otherwise, then appends generic ScaLAPACK pkg-config candidates and a CMake candidate if allowed.

`MKLPkgConfigDependency` resolves `MKLROOT`, calls the normal pkg-config path so common dependency fields are initialized, rejects GCC-on-Windows, and repairs unknown versions by reading the pkg-config `Version` variable or parsing old `compilers_and_libraries_*` path names.

`_set_libs()` requires `MKLROOT`, runs normal pkg-config library processing, chooses suffixes for Windows/static/shared, rewrites `mkl_intel_lp64` to `mkl_gf_lp64` for GCC, and inserts missing `mkl_scalapack_lp64` and `mkl_blacs_intelmpi_lp64` libraries near the beginning of link args. `_set_cargs()` passes `prefix=MKLROOT` into pkg-config and preserves system include flags for Fortran.

## Dependencies

The module depends on environment variable `MKLROOT`, Meson's pkg-config and CMake backends, option state, dependency candidates, filesystem paths, and compiler identity.

## Integration Points

`packages['scalapack']` registers the factory. The MKL candidate lets projects use `dependency('scalapack')` with Intel MKL installations whose pkg-config files omit required ScaLAPACK components. Generic pkg-config and CMake candidates support non-MKL distributions.

## Risks

The MKL path is tightly coupled to Intel's LP64/IOMP pkg-config names and `lib/intel64` layout. `MKLROOT` is mandatory for MKL handling even if pkg-config is otherwise discoverable. GCC-on-Windows is explicitly rejected. Link insertion position is heuristic and assumes early `-L`/`-Wl` placement. The `_set_cargs()` call signature is delicate because pkg-config static and allow-system parameters are positional in the base method.

## Test/Build Signals

Signals include static and shared candidate ordering, missing `MKLROOT`, MKL version recovery, GCC name rewriting, insertion of ScaLAPACK and BLACS libraries, Windows/static suffix behavior, Fortran include handling, and fallback to `scalapack-openmpi`, `scalapack`, or CMake.
