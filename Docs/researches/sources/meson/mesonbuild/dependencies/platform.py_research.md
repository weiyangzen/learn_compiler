# Research: sources/meson/mesonbuild/dependencies/platform.py

## Purpose

`platform.py` contains platform-specific dependency detection that does not fit broader categories. In this file, that means the `appleframeworks` dependency for linking one or more Apple system frameworks.

## Important APIs/Data Structures

- `AppleFrameworks` is an `ExternalDependency` subclass with type name `appleframeworks`.
- The dependency requires a non-empty `modules` kwarg containing framework names.
- `frameworks` stores requested module names, while `link_args` accumulates compiler-provided framework linker arguments.

## Control Flow

Construction initializes the base dependency, validates that at least one framework module was requested, and requires a C-like compiler. It then marks the dependency tentatively found and iterates each framework name. For each module, it calls `clib_compiler.find_framework(f, [])`. A non-clang compiler error causes a clean not-found result with empty args; other Meson exceptions propagate. If a module is found, its linker args are appended. If any module is missing, `is_found` is set false.

`log_info()` returns a comma-separated framework list for dependency logging.

## Dependencies

The module depends on Meson's dependency base classes, compiler `find_framework()` support, `MesonException`, and the central dependency package registry.

## Integration Points

`packages['appleframeworks']` registers the dependency for direct `dependency('appleframeworks', modules: [...])` use. Other framework-specific logic can use this for Apple system frameworks, while `ExtraFrameworkDependency` handles non-system framework paths.

## Risks

The dependency is all-or-nothing for `is_found`, but link args for earlier found frameworks may remain if a later module is missing. It does not add compile args because system framework headers are assumed to be available through compiler defaults. Framework support is inferred partly by exception text containing `non-clang`.

## Test/Build Signals

Tests should cover missing `modules`, multiple framework lookup, non-clang compiler behavior, missing individual modules, and successful link args such as `-framework Foundation`. Build validation is a target that includes and links against requested Apple frameworks.
