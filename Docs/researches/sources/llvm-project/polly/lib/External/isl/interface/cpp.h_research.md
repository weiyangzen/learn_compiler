# Research: sources/llvm-project/polly/lib/External/isl/interface/cpp.h

## Purpose

`cpp.h` declares the shared classes used to generate isl C++ bindings. It abstracts C API functions as C++ methods, provides type-printing utilities, and defines the base C++ generator/printer interfaces that concrete generators implement.

## Important APIs and Data Structures

- `Method` stores the owning `isl_class`, source `FunctionDecl`, generated method name, method kind, and callback parameters, and offers helpers for parameter counting, copy policy, argument-list traversal, and parameter-use printing.
- `NoCopyMethod`, `ConversionMethod`, and `EnumMethod` specialize method behavior for forwarding/conversion wrappers and enum setter methods.
- `cpp_type_printer` exposes virtual hooks for primitive isl type names, namespace/class qualification, callback type generation, parameter type generation, and return type generation.
- `cpp_generator` derives from `generator` and adds construction-type discovery, superclass method copying, implicit-conversion checks, subclass checks, and C-to-C++ name conversion.
- `cpp_generator::class_printer` defines the abstract printing contract for constructors, methods, get-methods, enum setters, overload variants, and full method headers.

## Control Flow

Concrete generators instantiate `cpp_generator`, then create `class_printer` subclasses for declarations or definitions. The shared printer walks the `isl_class` model and calls virtual `print_method`/`print_get_method` hooks while handling common variant logic. `Method` objects provide a uniform view of C parameters after accounting for member/static/constructor conventions.

## Dependencies

The header includes standard streams/strings/vectors and `generator.h`, which brings in Clang AST types and the extracted isl model. It relies on `std::function`, isl ownership annotations visible through Clang, and the naming conventions analyzed by `generator`.

## Integration Points

`plain_cpp.h` derives concrete declaration and implementation printers from this header. `cpp.cc` implements the shared behavior, and `cpp_conversion.cc` uses C++ type-name conversion. The header is the central interface between raw API extraction and language-specific C++ binding emission.

## Risks

Virtual printer contracts must stay aligned with `cpp.cc` call sequences; missing overrides cause incomplete generated output. Parameter numbering is subtle because C argument 0 may become `this`, constructor context, or a normal argument. Copy policy errors can produce double frees or dangling wrapper references in generated code. Callback handling is shared but concrete printers must define matching local wrapper variables.

## Test and Build Signals

Build signals include successful compilation against supported Clang versions and concrete generators. Output tests should verify method declarations/definitions match, constructor overloads are correct, automatic conversion methods use expected parameter types, enum methods drop enum arguments, and generated code compiles in both default and checked C++ modes.
