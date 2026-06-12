# Research: sources/llvm-project/polly/lib/External/isl/interface/cpp_conversion.cc

## Purpose

`cpp_conversion.cc` generates small C++ helper functions that convert isl wrapper objects between the default exception-checking bindings and the `checked::` bindings. It preserves object contents by copying the underlying isl pointer and handles type-based subclasses by casting back to the requested subclass.

## Important APIs and Data Structures

- `cpp_conversion_generator::generate()` emits the enclosing `namespace isl` and visits every extracted `isl_class`.
- `print()` emits both directions for each class: `check` and `uncheck`.
- `convert()` prints one conversion function using `manage(obj.copy())` in the target binding namespace.
- `cast()` recursively emits `.as<...>()` calls for type-based subclasses so conversions return the precise subclass wrapper.
- It uses the `classes` map inherited from `generator` and type names from `cpp_generator::type2cpp`.

## Control Flow

Generation prints namespace boilerplate, iterates all exported classes, and for each class prints a default-to-checked and checked-to-default conversion. For normal classes the body directly manages a copy in the target namespace. For type subclasses, `cast()` first walks to the immediate superclass conversion and appends downcast calls to recover the subclass type.

## Dependencies

The file depends on `cpp.h`, `cpp_conversion.h`, C stdio printing, maps/strings, and the class model created by `generator`. The emitted code assumes both default and checked C++ binding APIs provide `manage`, `copy`, and `as<T>()` functions.

## Integration Points

This generator complements `plain_cpp.cc`, which can emit both default and checked wrappers. Its output provides ergonomic conversion functions for users mixing those wrapper families, especially in tests or migration code.

## Risks

Because conversion copies the underlying isl object, it depends on valid `copy()` methods for every class. Subclass casting assumes generated `as<T>()` support and correct type-function metadata. Name collisions around `check`/`uncheck` or namespace qualification could break generated code if wrapper namespaces change.

## Test and Build Signals

Signals include generated conversion code compiling with default and checked C++ bindings, `check(uncheck(x))` and `uncheck(check(x))` preserving object values, subclass conversions returning the same logical subclass, and no leaks from copy/manage ownership transfer.
