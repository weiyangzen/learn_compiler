# Research: sources/llvm-project/polly/lib/External/isl/interface/cpp.cc

## Purpose

`cpp.cc` implements shared C++ binding-generation logic for isl's annotated C API. It classifies generated methods, maps C types to C++ wrapper types, discovers implicit conversions, copies superclass methods into convertible subclasses, handles callback argument lowering, and prints method headers and call argument lists used by concrete generators.

## Important APIs and Data Structures

- `cpp_generator` extends `generator` with construction-type discovery, superclass method copying, subclass checks, and `type2cpp` name conversion.
- `cpp_generator::class_printer` implements constructor/method group traversal, enum-set method generation, overload variant generation, get-method aliases, descendant overloads, and shared method-header printing.
- `Method`, `NoCopyMethod`, `ConversionMethod`, and `EnumMethod` model generated wrappers around C functions with different copy/conversion/enum semantics.
- `cpp_type_printer` converts isl primitive, callback, string, and object types into C++ declaration/return strings.
- Helper routines compare function signatures, compute copy depth, detect overriding, and generate callback argument/type strings.

## Control Flow

Construction begins in `cpp_generator`, which receives the extracted class/function model from `generator`, records implicit construction sources, and recursively copies eligible superclass methods into subclasses. Class printing walks constructors, enum setters, and method groups. For each method, it prints the direct wrapper, optional `get_` alias, copied-superclass forwarding wrapper, automatic conversion variants, and descendant overloads when enabled by the concrete printer.

## Dependencies

The file depends on Clang AST declarations through `cpp.h`/`generator.h`, string/vector/iostream utilities, `isl_config.h`, and annotation-derived metadata from `generator.cc`. It assumes isl naming conventions such as `isl_` prefixes, `get_` methods, ownership annotations, callback positions, and constructor annotations.

## Integration Points

`plain_cpp.cc` derives declaration and implementation printers from this shared machinery. `cpp_conversion.cc` reuses `cpp_generator::type2cpp`. The generated C++ headers depend on the method classification, type mapping, overload, and copy policy decisions implemented here.

## Risks

The override/copy algorithm is sensitive to superclass annotation order, method signatures, and conversion constructors; incorrect depth handling can hide or duplicate methods. Automatic conversion variant generation skips the first C argument by design, so static/member classification must be correct. Callback lowering assumes generated local names and data structures exist in concrete printers. Type mapping changes can break ABI or source compatibility in generated bindings.

## Test and Build Signals

Signals include successful compilation of the generator, stable generated C++ output, no duplicate ambiguous overloads, correct inherited methods for annotated subclasses, successful callback wrapper compilation, and tests that exercise implicit constructors, copied superclass methods, `get_` aliases, enum setters, and checked/default binding variants.
