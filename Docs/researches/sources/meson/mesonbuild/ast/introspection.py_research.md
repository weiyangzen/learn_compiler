# Research: sources/meson/mesonbuild/ast/introspection.py

## Purpose

This file provides `IntrospectionInterpreter`, an AST-only interpreter that extracts project metadata, dependencies, languages, subprojects, and build targets without requiring a configured build directory. It reuses the general AST evaluation support from `AstInterpreter` and selectively implements Meson functions that matter for introspection.

## Important APIs/Data Structures

- `_TARGET_KWARGS` maps build target type names to keyword names accepted by Meson's type-checking definitions.
- `BUILD_TARGET_FUNCTIONS` lists Meson functions that create build targets.
- `IntrospectionHelper` mimics the small subset of command-line option namespace data needed to construct an `Environment`.
- `IntrospectionInterpreter` stores `cross_file`, `backend`, `project_data`, `targets`, `dependencies`, and `project_node`.
- `func_project()` extracts project name, version, license, license files, subproject directory, subprojects, backend options, and declared languages.
- `func_dependency()` creates `IntrospectionDependency` records, preserving required/version/fallback information and whether the dependency call is conditional.
- `build_target()` creates an `IntrospectionBuildTarget` by instantiating a reduced real Meson `BuildTarget` class with sanitized keyword arguments.

## Control Flow

Construction creates or reuses an `Environment`, initializes the base `AstInterpreter`, and overrides handlers for `project`, `add_languages`, `dependency`, and build target functions.

`analyze()` is the top-level entry: it loads the root Meson file, performs AST sanity checks, parses the project, and then runs the interpreter. `func_project()` must be called once; it validates arguments, stores project metadata, loads option files, optionally discovers subprojects under the configured `subproject_dir`, initializes backend options, and tries to detect declared compilers for both host and build machines.

Subproject introspection is best-effort. `do_subproject()` constructs another `IntrospectionInterpreter` for a subproject and ignores Meson or runtime exceptions.

Build target handling first preserves source and `extra_files` AST nodes before flattening keyword arguments. It reduces kwargs to safe values needed to instantiate the real target class, allows empty sources, calls `process_compilers_late()`, then records target name, machine, id, type, defining file, build/install flags, outputs, source nodes, extra file nodes, flattened kwargs, and original function node.

## Dependencies

The file depends on compiler detection (`compilers`, `detect_compiler_for`), build target classes (`Executable`, `Jar`, `SharedLibrary`, `SharedModule`, `StaticLibrary`), `environment`, `mesonlib`, `MachineChoice`, `OptionKey`, parser node types, `type_checking` keyword schemas, and the introspection dataclasses from `ast/interpreter.py`.

## Integration Points

This is the high-level AST introspection entry point used by commands such as Meson introspection or rewrite modes that need metadata without running full configuration. It integrates with real Meson build classes to derive target ids, output names, default install behavior, and `build_by_default` behavior. It also feeds `project_data`, `targets`, and `dependencies` to higher-level tooling.

## Risks

- Compiler detection is attempted but failures are ignored because the interpreter evaluates all code paths; this can hide missing compiler information in introspection output.
- Subproject errors are swallowed, so missing or broken subproject metadata may silently disappear.
- Target creation uses a reduced keyword set to avoid crashes, which means introspection can diverge from full interpreter behavior for complex kwargs.
- `build_library()` returns only the shared side for `default_library == 'both'`, matching introspection needs but not representing both output targets.
- `flatten_kwargs()` drops unresolved `BaseNode` values unless `include_unknown_args` is enabled.

## Test/Build Signals

Relevant signals include tests for `meson introspect meson.build` without a build directory, project license/license_files extraction, subproject discovery, dependency fallback/version reporting, and target extraction for executables, libraries, modules, jars, and `build_target(target_type:)`. Regressions would show as missing targets/dependencies, incorrect build/install flags, or crashes during AST-only introspection.
