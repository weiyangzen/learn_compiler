# Research: sources/meson/mesonbuild/dependencies/factory.py

## Purpose

`factory.py` provides reusable machinery for constructing ordered dependency candidates across Meson's supported dependency methods. It centralizes how package-specific dependency factories translate method preferences into concrete candidate callables.

## Important APIs/Data Structures

- `DependencyFactory` stores a dependency name, ordered `DependencyMethods`, optional extra keyword arguments, and per-method candidate classes.
- `DependencyCandidate.from_dependency()` is used to normalize raw dependency classes into callable candidates.
- `_process_method()` filters method applicability, currently removing extra-framework candidates on non-Darwin machines.
- `factory_methods()` is a decorator for factory functions that need custom candidate construction while still honoring the `method` keyword.

## Control Flow

`DependencyFactory.__init__()` validates that methods requiring custom classes, such as config-tool, builtin, and system, actually receive implementations. It converts each provided class into a `DependencyCandidate` tied to the factory's name, while preserving already-custom candidates.

When called, the factory applies `process_method_kw()` to combine its allowed method list with user `method` restrictions, merges any `extra_kwargs` with call-time dependency kwargs, filters methods through `_process_method()`, attaches `(env, kwargs)` arguments to each candidate, and returns candidates in the requested order.

The `factory_methods()` decorator performs the same method filtering for hand-written factory functions. It wraps the original factory so callers only pass `(env, kwargs)`, while the wrapped function receives the method list as its third argument.

## Dependencies

This module depends on Meson's dependency base types, `MachineChoice`, and concrete backend classes for builtin, system, CMake, pkg-config, and extra-framework dependencies. It intentionally avoids package-specific logic apart from Darwin-only framework filtering.

## Integration Points

Most dependency modules register package factories in `packages` using either `DependencyFactory` or `factory_methods()`. The dependency resolver consumes the returned `DependencyCandidate` list and tries each backend until one satisfies the request. Per-factory `extra_kwargs` allow package registrations to force CMake modules or method-specific names without duplicating construction logic.

## Risks

Candidates are mutable because `c.arguments` is assigned during each call; reuse across concurrent or nested lookups could be surprising if the broader resolver ever becomes parallel. `_process_method()` only handles extra-framework platform filtering, so package-specific invalid methods must be handled elsewhere. Mutating and merging kwargs can hide conflicts if an `extra_kwargs` entry changes a caller-provided value.

## Test/Build Signals

Relevant tests should cover method filtering, `method:` keyword restrictions, non-Darwin exclusion of `EXTRAFRAMEWORK`, validation errors for missing custom classes, preservation of candidate order, and factory functions decorated with `factory_methods()`. Build behavior is visible indirectly through dependency lookup fallback order.
