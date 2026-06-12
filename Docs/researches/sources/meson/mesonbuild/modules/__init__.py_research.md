# Research: sources/meson/mesonbuild/modules/__init__.py

## Purpose

`modules/__init__.py` defines the shared base API for Meson modules loaded by `import('name')`. It gives modules a constrained `ModuleState` view of the interpreter, common module object classes, metadata, return-value packaging, and marker target classes used by specific modules.

## Important APIs and Data Structures

- `ModuleState` snapshots interpreter state and exposes helper methods for include arguments, program lookup, tool lookup, dependency lookup/override, tests, options, include-dir conversion, and language enabling.
- `ModuleObject`, `MutableModuleObject`, `NewExtensionModule`, `ExtensionModule`, and `NotFoundExtensionModule` define module object behavior and method registration.
- `ModuleInfo` records module name plus added/deprecated/unstable/stabilized metadata.
- `ModuleReturnValue` wraps a script-visible return value and the new build objects that the interpreter must register.
- Marker target classes include `GResourceTarget`, `GirTarget`, `TypelibTarget`, and `VapiTarget`.
- `is_module_library()` recognizes module-generated `.gir` and `.typelib` outputs.

## Control Flow

When a module method is called, the interpreter creates a `ModuleState` and passes it with positional and keyword arguments. Module methods may return plain Meson values or `ModuleReturnValue`; the latter separates the user-visible return from side-effect build objects. `NewExtensionModule` installs a `found()` method by default. Legacy `ExtensionModule` still stores the interpreter directly while newer code is encouraged to use `ModuleState`.

## Dependencies

This base layer depends on Meson build objects, dependencies, `mesonlib`, `mlog`, option keys, include directories, machine choices, and external programs. Several methods intentionally call interpreter internals such as `find_program_impl()`, `func_dependency()`, `func_test()`, `build_incdir_object()`, and `add_languages()`.

## Integration Points

All module implementations in `mesonbuild/modules` depend on these classes. `ModuleState.find_tool()` integrates with program overrides, machine-file binary entries, pkg-config variables, and fallback program lookup. `override_dependency()` and `overridden_dependency()` integrate with Meson's dependency override table. `postconf_hook()` gives modules a hook to mutate final build state after configuration.

## Risks

The file is a stability boundary between modules and interpreter internals, but comments acknowledge it is incomplete and legacy modules still access `self.interpreter`. `ModuleState` captures many references at construction time, so stale state is possible if module methods retain it. Dependency override errors depend on accurate source-node locations. `ModuleReturnValue` asserts `new_objects` is a list, making tuple callers fail at runtime.

## Test and Build Signals

Signals include module import tests for `found()`, dependency override conflict tests with useful locations, `find_tool()` paths through overrides, machine files, pkg-config, and normal lookup, plus module methods that return `ModuleReturnValue` and cause new targets/data to be registered. Type and behavior tests should verify newer modules can avoid direct interpreter access.
