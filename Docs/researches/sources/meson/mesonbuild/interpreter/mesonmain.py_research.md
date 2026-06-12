# Research: sources/meson/mesonbuild/interpreter/mesonmain.py

## Purpose
`mesonmain.py` implements the `meson` built-in object exposed to Meson build files. It provides methods for script registration, directory/root queries, compiler lookup, cross-build introspection, dependency and program overrides, project metadata, machine properties, development environments, and formatted build options.

## Important APIs/Data Structures
- `MesonMain` is a `MesonInterpreterObject` bound to a `build.Build` and the active `Interpreter`.
- `_find_source_script()` resolves script programs or file objects and returns backend executable serialization.
- `_process_script_args()` converts script arguments such as `File`, `BuildTarget`, `CustomTarget`, `CustomTargetIndex`, and `Program` into build-relative strings.
- `add_install_script_method()`, `add_postconf_script_method()`, and `add_dist_script_method()` append serialized scripts to `Build`.
- Query methods expose source/build roots, backend name, cross-build state, project metadata, Meson version, compiler objects, properties, and build options.
- Override methods update find-program and dependency override registries.

## Control Flow
Public methods are registered through `InterpreterObject.method()` and guarded by decorators such as `typed_pos_args`, `typed_kwargs`, `noPosargs`, `noKwargs`, `FeatureNew`, and `FeatureDeprecated`. Calls arrive from `InterpreterBase.method_call()`, have their arguments validated, and then mutate or query the build/interpreter state.

Script methods first normalize non-string arguments, mark referenced generated targets as build-by-default when needed, resolve the script executable, then append the resulting serialization to the appropriate build list. Dependency override creates a shallow dependency copy, renames it, expands static/default-library combinations, and stores `DependencyOverride` records keyed by dependency identifier.

## Dependencies
- Build graph classes from `mesonbuild.build`.
- Dependency objects and identifier helpers from `mesonbuild.dependencies`.
- Backend executable serialization through `interpreter.backend`.
- Environment, coredata, options, machine choice, and command-line formatting helpers.
- Runtime validation and feature gates from `interpreterbase` decorators and `type_checking`.

## Integration Points
- Build files call these methods as `meson.*`.
- Backend implementations consume `build.install_scripts`, `postconf_scripts`, `dist_scripts`, dependency overrides, development environments, and dependency manifest names.
- Compiler lookup ties into interpreter compiler maps and coredata compiler records.
- Cross-file and machine properties are surfaced through `get_external_property()` and `has_external_property()`.

## Risks
- Script argument conversion mutates target `build_by_default`, so install script arguments can change build graph behavior.
- Dependency overrides are order-sensitive and reject duplicates after a dependency has been resolved.
- `meson.get_compiler()` can return compilers initialized by another subproject only through a broken-feature compatibility path.
- Root and directory methods differ subtly between current, project, and global roots.
- Built program scripts may be rejected unless a method explicitly allows them.

## Test/Build Signals
- Interpreter tests for `meson.add_*_script`, `override_dependency`, `override_find_program`, and root directory methods validate behavior.
- Cross-build tests should cover `can_run_host_binaries()`, `get_external_property()`, and native/build machine compiler lookup.
- Backend tests must observe generated script serializations and dependency override resolution.
