# Research: sources/llvm-project/polly/lib/External/isl/interface/plain_cpp.h

## Purpose

`plain_cpp.h` declares the concrete C++ binding generator and its declaration/implementation printer classes. It specializes the shared `cpp_generator` machinery into actual wrapper class output for default and checked isl C++ APIs.

## Important APIs and Data Structures

- `checked_cpp_type_printer` overrides primitive isl type names and namespace behavior for checked bindings.
- `plain_cpp_generator` derives from `cpp_generator`, stores the `checked` mode flag, and declares generation/printing helpers for classes, implementations, callbacks, invalid handling, type printing, and parameter conversion.
- `plain_printer` extends `cpp_generator::class_printer` with persistent callback helpers, full method headers, callback data declarations, public method printing, and special `id` hooks.
- `decl_printer` emits declarations for wrapper classes, factories, constructors, pointer methods, downcasts, context access, persistent callbacks, methods, and special `id` APIs.
- `impl_printer` emits method bodies, pointer checks, factories, constructors/destructors, callback bodies, argument validity checks, wrapped C calls, return handling, and special `id` bodies.

## Control Flow

The extractor constructs `plain_cpp_generator` with `checked` false or true and calls `generate()`. The generator traverses the inherited class model and delegates declaration or implementation emission to printer subclasses, while shared `cpp_generator` code drives method grouping and variant generation.

## Dependencies

The header includes C++ `functional` and `memory`, plus `cpp.h` and `generator.h`. It depends on Clang AST types, the shared method model, and standard stream/string types imported by the included headers.

## Integration Points

`extract_interface.cc` selects this generator for `plain_cpp` and `checked_cpp` output. `plain_cpp.cc` implements the declarations, and `cpp_conversion` expects the generated checked/default namespaces and wrapper APIs to exist.

## Risks

The class hierarchy has many virtual hooks; declaration and implementation printers must stay symmetric or generated code will have declarations without definitions or mismatched signatures. The `checked` flag changes emitted type names and error behavior, so helper functions must consistently consult it. Callback and special `id` hooks must line up with method classification in `generator.cc`.

## Test and Build Signals

Build signals include this header and its implementation compiling with supported Clang/C++ versions. Generated-output tests should compare declarations to implementations, compile both `plain_cpp` and `checked_cpp` outputs, and exercise pointer ownership, callbacks, downcasts, special `id` methods, and primitive return handling.
