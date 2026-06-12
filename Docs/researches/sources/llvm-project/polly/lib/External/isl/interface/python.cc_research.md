# Research: sources/llvm-project/polly/lib/External/isl/interface/python.cc

## Purpose

`python.cc` implements the Python binding generator for isl. It emits Python wrapper classes backed by `ctypes`, including constructor dispatch, method wrappers, type checks, ownership copying, callback marshaling, overload selection, subclass/upcast support, enum-set convenience methods, and function signature metadata.

## Important APIs and Data Structures

- `type2python` maps C `isl_` type names to Python class names.
- Methods on `python_generator` print method arguments/headers, class headers, type checks, copies, callbacks, argument conversions, return handling, constructor variants, special constructors/methods, upcast constructors, `__new__`, `__repr__`, copy callbacks, ctypes `argtypes`/`restype`, and class/method bodies.
- Callback support prints Python callable wrappers, exception capture/rethrow logic, and persistent callback failure checks.
- Overload support emits dispatcher code that tries argument-check combinations for methods sharing a generated Python name.
- Class generation emits inheritance relationships from type/subclass metadata and records generated classes in `done`.

## Control Flow

`generate()` prints binding code for all extracted classes. For each class, the generator emits ctypes metadata, class header/inheritance, `__new__`, constructors, special methods, regular methods, enum setter helpers, persistent callback handling, and representation/copy helpers. Method wrappers validate Python argument counts and types, convert wrapper objects to C pointers or primitive values, call the C function through `lib`, check errors, and wrap returned isl pointers back into Python objects.

## Dependencies

The file depends on `python.h`, `generator.h`, Clang AST types, standard C++ printing utilities, and isl C API naming/ownership conventions. The generated code depends on Python `ctypes`, a loaded isl library object, wrapper base conventions, and generated class names matching C type names.

## Integration Points

`extract_interface.cc` selects this generator with the `python` language option. It shares class/method classification with the C++ generators through `generator.cc`, so exported C headers drive both Python and C++ binding surfaces.

## Risks

`ctypes` signatures must exactly match C prototypes or calls can corrupt memory. Ownership handling is subtle: copied/taken/kept arguments determine whether Python wrappers call copy or release. Callback exception handling must preserve Python exceptions across C callback boundaries. Overload dispatch depends on generated type-check order and can become ambiguous. Special cases for `id` user data and subclass upcasts need consistency with the C API.

## Test and Build Signals

Signals include generated Python importing successfully, ctypes `argtypes`/`restype` matching expected C functions, constructors and overloaded methods dispatching correctly, callback tests including exception propagation, object lifetime tests under reference counting, subclass/upcast behavior, enum setter helpers, and parser/printer round trips through Python wrappers.
