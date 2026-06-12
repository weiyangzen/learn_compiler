# Research: sources/llvm-project/polly/lib/External/isl/interface/generator.h

## Purpose

`generator.h` declares the language-neutral data model and helper interface used by isl binding generators. It defines how exported isl C types/functions are represented as classes, methods, subclasses, enum setters, callbacks, and conversion metadata.

## Important APIs and Data Structures

- `set_enum` records one enum value, its C enum name, and the generated method name that sets it.
- `function_name_less` and `function_set` keep `FunctionDecl *` groups sorted by function name.
- `isl_class` stores class names, superclass/subclass names, the defining `RecordDecl`, constructors, persistent callbacks, enum setters, grouped methods, type-subclass mappings, `_to_str`/`_copy`/`_free` functions, copied-method metadata, and construction conversions.
- `generator` owns the `classes` map, function-name index, automatic conversion map, and many static helpers for annotations, ownership, type classification, callbacks, and method naming.

## Control Flow

Concrete generators receive source-manager and declaration sets, call the base `generator` constructor, then traverse the populated `classes` map during `generate()`. Helper methods are used both during construction and later output printing to decide whether a function is static, mutating, a constructor, a callback, a string/primitive type, or an isl object.

## Dependencies

The header includes standard maps/sets/strings/vectors and `<clang/AST/Decl.h>`. It uses Clang `RecordDecl`, `FunctionDecl`, `ParmVarDecl`, `QualType`, and `FunctionProtoType`, plus local annotation conventions supplied by `extract_interface.cc`.

## Integration Points

`cpp.h`, `plain_cpp.h`, `cpp_conversion.h`, and `python.h` all derive from or consume the structures in this header. It is the shared contract between AST extraction and language-specific code emission.

## Risks

Because this header exposes shared mutable structures, adding fields or changing classification semantics can affect every generator. The model assumes each exported class has copy/free functions and that C API names map cleanly to methods by prefix stripping. Subclass and conversion metadata must remain consistent or generated overloads and downcasts become invalid.

## Test and Build Signals

Build signals include all generator sources compiling against the same Clang AST API. Behavioral signals include generated outputs agreeing across C++, conversion, and Python generators for the same annotated inputs, and targeted tests for ownership annotations, overload grouping, subclass discovery, and automatic conversion metadata.
