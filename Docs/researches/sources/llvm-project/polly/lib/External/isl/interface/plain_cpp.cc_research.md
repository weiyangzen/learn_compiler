# Research: sources/llvm-project/polly/lib/External/isl/interface/plain_cpp.cc

## Purpose

`plain_cpp.cc` implements the concrete generator for isl's C++ wrapper bindings. It emits class declarations and inline implementations, including ownership-managing wrapper classes, constructors, methods, checked/error-throwing behavior, callbacks, downcasts for type subclasses, stream insertion, and special support for `isl::id` user data.

## Important APIs and Data Structures

- `plain_cpp_generator::generate()` emits namespace structure, forward declarations, class declarations, and implementations.
- Declaration printing is handled by `decl_printer`, which emits factories, protected/public constructors, assignment/destructor, pointer accessors, downcast templates, context access, persistent callback storage, and method prototypes.
- Implementation printing is handled by `impl_printer`, which emits factory bodies, constructors/destructors, pointer copy/get/release, method calls, argument checks, callback wrappers, return handling, and error/exception checks.
- `plain_printer` provides common helpers for persistent callback prototypes, full method headers, callback data declarations, special `id` methods, and public method ordering.
- `checked_cpp_type_printer` and generator helpers choose return/parameter types for default versus checked bindings.

## Control Flow

Generation prints `namespace isl`, optionally nested `namespace checked`, then walks all extracted classes three times: forward declarations, declarations, and implementations. Each class declaration emits raw-pointer factories and wrapper class members, then public methods produced by shared `cpp_generator` traversal. Implementations wrap C calls, prepare converted arguments/callback data, check invalid/null/error states according to binding mode, and translate C return values back into wrapper objects or primitives.

## Dependencies

The file depends on `plain_cpp.h`, `cpp.h`, `generator.h`, Clang AST metadata, standard formatting/memory/functional utilities, and isl C API conventions such as `copy`, `free`, `get_ctx`, `to_str`, ownership annotations, `isl_bool`, `isl_stat`, and persistent callback signatures.

## Integration Points

This is the main producer of isl C++ bindings consumed by C++ users and Polly-adjacent tooling. It builds on shared method grouping from `cpp.cc`, and its checked namespace output is paired with conversion helpers from `cpp_conversion.cc`. Generated wrappers call directly into the C API declared by headers such as `union_map.h`, `union_set.h`, and `val.h`.

## Risks

Generated ownership code is high-risk: copy/get/release/destructor and argument-transfer logic must exactly match isl annotations. Error handling differs between default and checked bindings, so return conversion and invalid-object paths must remain consistent. Persistent callback support must manage shared callback data and exceptional execution carefully. Generated `id` user-data support and C++17 optional handling are special cases that can break portability.

## Test and Build Signals

Signals include generated C++ headers compiling in default and checked modes, wrapper RAII tests showing no leaks or double frees, method calls matching C API behavior, callback tests including exceptions/errors, `as/isa` subclass downcasts, stream insertion using `_to_str`, `id` user-data tests, and compatibility builds across supported C++ standards and Clang-extracted APIs.
