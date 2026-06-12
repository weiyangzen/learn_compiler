# Research: sources/llvm-project/polly/lib/External/isl/interface/cpp_conversion.h

## Purpose

`cpp_conversion.h` declares the `cpp_conversion_generator`, a generator that emits C++ conversion helpers between default isl bindings and checked isl bindings.

## Important APIs and Data Structures

- `cpp_conversion_generator` derives from `generator`.
- Private helpers are `cast`, `convert`, and `print`, each operating on an `isl_class` and namespace/function-name strings.
- The public constructor forwards source manager, exported types, exported functions, and all functions to the base `generator`.
- `generate()` is the virtual entry point used by the extractor driver.

## Control Flow

The driver constructs this generator after extracting annotated isl declarations, then calls `generate()`. The implementation iterates the inherited class map and emits conversion functions for each class.

## Dependencies

The header includes `generator.h`, so it depends on Clang AST declarations and the extracted class/function model. It also uses standard `set` and the `isl_class` structure through the base header.

## Integration Points

`extract_interface.cc` selects this generator when the requested output language is `cpp_conversion`. It pairs with `plain_cpp` output for projects that need both checked and unchecked C++ wrapper APIs.

## Risks

The declaration intentionally exposes only a narrow generator interface; any changes to class storage or constructor parameters in `generator` must be mirrored here. The emitted conversion code depends on concrete C++ binding APIs being generated in compatible form.

## Test and Build Signals

Build signals include successful compilation of this header/source pair with the extractor. Integration tests should invoke the extractor with `-language=cpp_conversion`, compile the generated output with C++ bindings, and exercise conversions for normal classes and type subclasses.
