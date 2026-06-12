# Research: sources/llvm-project/polly/lib/External/isl/interface/python.h

## Purpose

`python.h` declares `python_generator`, the concrete generator that emits Python `ctypes` bindings from the shared isl interface model.

## Important APIs and Data Structures

- `python_generator` derives from `generator` and stores a `set<string> done` to track emitted classes.
- Public construction forwards source manager, exported types, exported functions, and all functions to the base generator; `generate()` is the output entry point.
- Private helpers cover method/class printing, type checks, copy semantics, callbacks, call argument generation, ctypes signature metadata, constructor/special method generation, upcast constructors, `__new__`, representation, callback copying, overloads, and enum setters.

## Control Flow

The extractor constructs `python_generator` and calls `generate()`. The implementation traverses the inherited `classes` map, using `done` to avoid duplicate class output while recursively handling superclass dependencies, then emits Python code for each constructor, method group, overload, and enum setter.

## Dependencies

The header includes `<set>`, Clang `Decl` declarations, and `generator.h`. It depends on the shared `isl_class` model, `function_set`, Clang `QualType`/`FunctionDecl`/`ParmVarDecl`, and standard strings/vectors from included headers.

## Integration Points

`extract_interface.cc` selects this generator for Python output. The generated code is intended to wrap the same exported C API that C++ generators consume, providing a parallel language binding from the same annotations.

## Risks

The broad set of private helpers reflects many generation paths; declaration and implementation changes in `generator` can easily require coordinated updates here. Python type names derived from C names must remain unique. Callback and overload helpers depend on exact Clang type classification and ownership annotations.

## Test and Build Signals

Build signals include compiling this generator with the extractor. Output signals include generated Python syntax/import success, complete class emission without duplicates, valid ctypes signatures, working constructors/method overloads, callback behavior, and parity with C++ binding coverage for exported classes.
