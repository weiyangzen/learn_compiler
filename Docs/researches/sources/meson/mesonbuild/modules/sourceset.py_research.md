# Research: sources/meson/mesonbuild/modules/sourceset.py

## Purpose

This file implements Meson's `sourceset` module, a rule-based source and dependency collector. It lets build definitions declare conditional sources once, then apply a configuration dictionary or `ConfigurationData` object to get the enabled source/dependency subset.

## Important APIs/Data Structures

- `SourceSetRule`: named tuple storing enabling keys, enabling dependencies, true-branch sources, true-branch extra dependencies, nested source sets, false-branch sources, and false-branch dependencies.
- `SourceFiles`: named tuple containing ordered sets of selected sources and dependencies.
- `SourceSetImpl`: mutable module object exposing `add`, `add_all`, `all_sources`, `all_dependencies`, and `apply`.
- `SourceFilesObject`: immutable result object exposing `sources()` and `dependencies()`.
- `SourceSetModule`: extension module exposing `source_set()`.

## Control Flow

`source_set()` returns a fresh `SourceSetImpl`. `add()` validates that the set has not been queried, normalizes positional versus keyword source forms, splits `when` into string keys and dependency conditions, splits source-like arguments from dependency-like arguments, checks directory-entry issues for file names, and records a `SourceSetRule`. `add_all()` similarly records nested source sets and freezes nested sets once referenced.

Queries freeze the source set. `all_sources()` and `all_dependencies()` call `collect()` with every key enabled and `all_sources=True`, causing both enabled sources and false-branch sources to be gathered for complete visibility. `apply()` builds a lookup function over a dict or `ConfigurationData`, with optional strict missing-key errors, then calls `collect()` with `all_sources=False`. `collect()` walks rules in order, adds true-branch sources/deps when dependency conditions are found and config keys are true, recursively collects nested source sets, and otherwise includes false-branch entries.

## Dependencies

The module depends on Meson build source types (`GeneratedList`, `CustomTarget`, `CustomTargetIndex`), dependency objects, `mesonlib.File`, `OrderedSet`, `ConfigurationData`, typed interpreter decorators, and Meson feature gating through `FeatureNew`.

## Integration Points

It integrates with Meson DSL calls through `import('sourceset')`. The resulting source and dependency lists feed target constructors, while `ConfigurationData` commonly comes from compiler checks or project options. Nested source sets allow larger projects to compose conditional source rules across modules.

## Risks

Mutation after query is prohibited through `frozen`, so call ordering is significant. Strict `apply()` can fail if configuration keys are absent; non-strict mode silently disables missing keys. Dependency conditions affect whether a rule is enabled, while dependencies in `if_true` or `if_false` are collected differently, so misuse can accidentally make optional dependencies unconditional or invisible. The recursive collection has no explicit cycle detection, so cyclic nested source sets would be risky if constructed.

## Test/Build Signals

Useful signals include tests for positional and keyword `add()` forms, `if_true`/`if_false` behavior, dependency conditions, strict and non-strict `apply()`, duplicate-preserving order through `OrderedSet`, freeze errors after query, nested source set collection, and feature warnings for `Dependency` in `if_false`.
