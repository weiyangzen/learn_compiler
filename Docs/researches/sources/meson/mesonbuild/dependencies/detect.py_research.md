# Research: sources/meson/mesonbuild/dependencies/detect.py

## Purpose
This file implements high-level external dependency discovery dispatch. It manages lazy package registration, dependency cache identifiers, candidate construction, dependency lookup logging, required/optional failure behavior, and generic fallback methods.

## Important APIs and Data Structures
`DependencyPackages` is a lazy `UserDict` whose `defaults` map package names to submodules that populate `packages`. `packages` is the global dependency registry and `_packages_accept_language` records dependencies that allow a `language` kwarg. `get_dep_identifier()` creates a stable cache key from dependency name and selected kwargs. `find_external_dependency()` runs candidate generators and returns a found dependency or `NotFoundDependency`. `_build_external_dependency_list()` builds package-specific or generic candidates.

## Control Flow
`get_dep_identifier()` starts with the dependency name, merges dependency keyword defaults, skips non-cache-affecting keys, normalizes list and enum values, and returns a tuple key. `find_external_dependency()` validates `language`, computes display/log names, builds candidates if needed, then instantiates each candidate. It checks versions, logs success with details and version info, or collects exceptions and tried methods. Required failure rethrows the first meaningful exception or raises a generic not-found exception; optional failure returns `NotFoundDependency`. `_build_external_dependency_list()` first checks `packages`, otherwise uses explicit or automatic methods in pkg-config, framework-on-Darwin, and CMake order, with DUB only when explicitly requested.

## Dependencies
The file depends on `collections`, `importlib`, `enum`, `DependencyCandidate`, `ExternalDependency`, `DependencyException`, `DependencyMethods`, `NotFoundDependency`, `listify`, `PerMachine`, `MesonBugException`, `MesonException`, and `mlog`.

## Integration Points
The Meson interpreter's `dependency()` calls ultimately route through this file. `coredata.DependencyCache` uses `get_dep_identifier()` keys. Package modules such as Boost, CUDA, and Coarray register entries in `packages`, often through lazy imports configured in `dependencies/__init__.py`.

## Risks
The assertion on `DEPENDENCY_KWS` length intentionally forces review when dependency kwargs change; failing to update cache handling would break at runtime. Mutating a `DependencyCandidate`'s `arguments` field for registered candidates means shared candidate instances must not retain stale context. Generic automatic discovery order affects user-visible behavior and must remain deliberate. Unexpected non-Meson exceptions are wrapped as `MesonBugException`, signaling detector bugs rather than normal not-found cases.

## Test and Build Signals
Tests should cover cache key normalization, skipped kwargs, lazy default imports, language kwarg rejection, package-specific class/factory/candidate entries, optional not-found returns, required error precedence, Darwin framework inclusion, explicit DUB method, and auto fallback ordering through pkg-config then CMake.
