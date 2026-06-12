# Research: sources/meson/mesonbuild/interpreter/dependencyfallbacks.py

## Purpose

This file implements `DependencyFallbacksHolder`, Meson's interpreter-side coordinator for resolving dependencies from cache, external system lookup, existing subprojects, configured fallback subprojects, wrap-provided implicit fallbacks, and dependency overrides. It preserves consistent dependency results across repeated lookups and handles wrap mode, forced fallback, no-fallback, version checks, fallback variables, and required/optional behavior.

## Important APIs and Data Structures

- `DependencyFallbacksHolder.__init__()` records interpreter, machine, coredata, build, environment, wrap resolver, fallback policy, default options, and the validated dependency names.
- `set_fallback()` translates legacy `dependency(..., fallback: ...)` information into `subproject_name` and `subproject_varname`, while enforcing mutual exclusion with `allow_fallback`.
- `_subproject_impl()` records the fallback subproject and optional variable name.
- Candidate functions implement each resolution source: `_do_dependency_cache()`, `_do_dependency()`, `_do_existing_subproject()`, and `_do_subproject()`.
- `_get_subproject_dep()` retrieves a dependency from an overridden dependency cache or subproject variable, validates versions, logs the result, and returns either a found dependency or not-found object.
- `_get_cached_dep()` checks explicit and implicit dependency overrides first, then coredata dependency cache, with special handling for forced fallback and cached version mismatch.
- `_get_candidates()` constructs the ordered candidate list used by `lookup()`.
- `lookup()` is the main public resolution method. It applies wrap mode, force-fallback settings, implicit wrap providers, required state, candidate iteration, dependency override registration, and final error/not-found behavior.
- `_notfound_dependency()` creates a `NotFoundDependency`; `_check_version()` centralizes version requirement evaluation.

## Control Flow

Construction validates dependency names: empty names are rejected, version operators in names are rejected, and duplicates are rejected. Optional fallback metadata can then be attached through `set_fallback()`.

`lookup()` first adjusts the display name for requested modules and reads `required`. It then evaluates `wrap_mode` and `force_fallback_for` from `coredata.optstore` to set `nofallback` and `forcefallback`. If no explicit fallback is configured and fallbacks are allowed, it asks the wrap resolver for an implicit provider and enables it when forced, explicitly allowed, required, or already configured.

The candidate list is ordered to prefer cached results, then already-configured fallback subprojects, then external system dependencies unless fallback is forced, then configuring the fallback subproject. Each candidate is invoked with `required` set only for the final candidate. A found dependency is registered as an implicit dependency override for every requested name, making later lookups consistent. If a required lookup exhausts candidates or receives a cached not-found result, `DependencyException` is raised. Optional lookups return a not-found dependency when nothing works.

Fallback subproject configuration logs why it is happening, respects no-fallback mode, and injects `default_library=static` or `default_library=shared` into forced options when the original dependency requested `static`. After configuration, dependency retrieval prefers overridden dependencies, then wrap-provided or explicit variable names.

## Dependencies

This file depends on `mlog` for user-facing status, `dependencies` for external lookup and identifiers, `build.DependencyOverride` for consistent subsequent results, `WrapMode` for fallback policy, `stringlistify`, `version_compare_many`, and `SubProject` from `mesonlib`, `OptionKey` for option access, and interpreter base exceptions and feature tracking. It also relies on interpreter state: `coredata`, `build`, `environment`, `environment.wrap_resolver`, `subprojects`, `do_subproject()`, and `current_node`.

## Integration Points

The holder sits between `dependency()`-style DSL calls and Meson's dependency system. External dependencies are resolved through `dependencies.find_external_dependency()` and cached into `coredata.deps`. Subproject dependencies are resolved through `interpreter.do_subproject()`, `interpreter.subprojects`, `SubprojectHolder.get_variable_method()`, and dependency overrides in `build.dependency_overrides`.

Wrap integration happens through `environment.wrap_resolver.find_dep_provider()` for implicit providers and `wrap_resolver.get_varname()` for legacy variable-name fallbacks. Build option integration happens through `wrap_mode`, `force_fallback_for`, and fallback `default_options`. Feature tracking is used for specific dependency types such as MPI, Pcap, Vulkan, LibWMF, and OpenMP.

## Risks

Candidate ordering is correctness-critical. Changing cache, external lookup, existing subproject, or configure-subproject order can alter user-visible dependency selection. Required handling is also subtle because only the final candidate is truly required, allowing earlier candidates to fail without aborting.

Version mismatch behavior differs between cached disk dependencies and overrides: cached disk mismatches can trigger fresh lookup, while override mismatches return a not-found dependency and log the mismatch. Forced fallback must avoid accidentally reusing cached external dependencies when a fallback subproject is configured. No-fallback mode must stop subproject configuration without preventing external lookup unless other policy says so.

Legacy fallback variable behavior is risky because missing variables, variables that are not dependency objects, missing dependency overrides, and wrap-provided varnames all have different warnings and return paths. Static/shared requests affect fallback subproject defaults, which can change the entire fallback build.

## Test and Build Signals

Useful signals include dependency tests covering cache hits, cache misses, explicit overrides, implicit overrides after a found dependency, version requirements, not-found caching, required and optional lookups, `wrap_mode` values, `force_fallback_for`, `allow_fallback`, legacy `fallback` arrays, implicit wrap providers, existing configured subprojects, failed subproject configuration, subproject variable retrieval, and static/shared fallback defaults. Repeated dependency lookups should return consistent results through dependency overrides.
