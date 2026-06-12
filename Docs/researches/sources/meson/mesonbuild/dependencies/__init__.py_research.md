# Research: sources/meson/mesonbuild/dependencies/__init__.py

## Purpose
This file is the public package entry point for Meson's dependency subsystem. It re-exports dependency base classes and discovery functions, and it registers lazy default modules for known dependency names.

## Important APIs and Data Structures
The file imports and exposes `Dependency`, `InternalDependency`, `ExternalDependency`, `SystemDependency`, `BuiltinDependency`, `NotFoundDependency`, `ExternalLibrary`, `DependencyException`, `DependencyMethods`, `MissingCompiler`, `find_external_dependency`, `get_dep_identifier`, and `get_leaf_external_dependencies`. `__all__` defines the public import surface. `packages.defaults` maps dependency names such as `boost`, `cuda`, `coarray`, `llvm`, `mpi`, and many misc packages to submodules that populate `packages` on demand.

## Control Flow
Importing the package immediately imports base and detect symbols, then mutates `packages.defaults`. Actual dependency implementation modules are not imported until `DependencyPackages.__missing__()` in `detect.py` sees a registered default name and imports the corresponding submodule.

## Dependencies
The file depends directly on `.base` and `.detect`. Its large explanatory docstring documents expected dependency implementation patterns and factory registration.

## Integration Points
Meson interpreter code can import common dependency symbols from `mesonbuild.dependencies` rather than individual modules. The lazy defaults table integrates with `find_external_dependency()` by making package-specific detectors available without up-front importing every dependency module.

## Risks
The default mapping must stay synchronized with implementation modules; a missing or renamed module causes lazy import failures. Public `__all__` should include new exported symbols when the dependency API grows. The docstring includes examples and design guidance that can become stale if factory conventions change.

## Test and Build Signals
Signals include importing `mesonbuild.dependencies`, resolving `packages['boost']`, `packages['cuda']`, and `packages['coarray']` through lazy import, and preserving public imports listed in `__all__`. Tests should verify default package registration without importing all dependency modules eagerly.
