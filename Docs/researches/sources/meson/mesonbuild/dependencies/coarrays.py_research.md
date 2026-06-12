# Research: sources/meson/mesonbuild/dependencies/coarrays.py

## Purpose
This file implements Meson's dependency support for Fortran coarrays. It chooses among pkg-config, CMake OpenCoarrays, and compiler built-in/system fallback behavior based on the Fortran compiler and requested dependency methods.

## Important APIs and Data Structures
`coarray_factory()` is a dependency factory decorated with supported methods `{PKGCONFIG, CMAKE, SYSTEM}`. It detects the Fortran compiler ID and returns `DependencyCandidate` instances. `CoarrayDependency` is the system fallback implementation and sets compiler/link flags for GCC, Intel, Intel-cl, and NAG Fortran compilers.

## Control Flow
The factory forces `kwargs['language'] = 'fortran'`, detects the Fortran compiler, and for GCC prefers OpenCoarrays through pkg-config packages `caf-openmpi` and `caf`, then CMake package `OpenCoarrays` with default module `OpenCoarrays::caf_mpi`. If system detection is allowed, it appends `CoarrayDependency`. The system dependency checks compiler ID: GCC falls back to single-image `-fcoarray=single`, Intel uses shared coarray flags, Intel-cl uses `/Qcoarray:shared`, and NAG marks the dependency found with no extra args.

## Dependencies
The file depends on `DependencyCandidate`, `DependencyMethods`, `detect_compiler`, `SystemDependency`, `CMakeDependency`, `packages`, `PkgConfigDependency`, and the `factory_methods` decorator.

## Integration Points
The module registers `packages['coarray'] = coarray_factory`. It integrates with Meson's Fortran compiler registry and dependency method filtering. Downstream build targets receive compile/link flags through the chosen dependency candidate.

## Risks
Only known compiler IDs get built-in/system behavior; other Fortran compilers can produce a not-found system dependency. GCC's system fallback is single-image only, which satisfies compilation but not parallel coarray semantics. The CMake default module is only injected when the user did not provide modules.

## Test and Build Signals
Tests should verify candidate ordering for GCC, method filtering, default CMake module injection, and system fallback flags for GCC, Intel, Intel-cl, and NAG. Build command signals include `-fcoarray=single`, `-coarray=shared`, or `/Qcoarray:shared`.
