# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/MLProgramAttributes.td

## Purpose
This TableGen file defines MLProgram dialect attributes. Its main content is `MLProgram_ExternAttr`, which marks a global value as externally resolved.

## Important APIs/data structures
`MLProgram_Attr` is the local base class for attributes in `MLProgram_Dialect`. `MLProgram_ExternAttr` uses `TypedAttrInterface`, has an `AttributeSelfTypeParameter` named `type`, mnemonic `extern`, empty assembly format, and mnemonic alias generation.

## Control flow
TableGen includes base attribute infrastructure, builtin attribute interfaces, and `MLProgramBase.td`, then declares the base attr class and the external attribute definition. Generated C++ declarations and definitions are emitted by the IR CMake file.

## Dependencies
Dependencies include `AttrTypeBase.td`, `BuiltinAttributeInterfaces.td`, and the MLProgram dialect definition. The attribute depends on MLIR's typed attribute interface to report its own type.

## Integration points
The attribute is intended for use as a `GlobalOp` value to indicate implementation-defined external resolution keyed by the global symbol name. It integrates with default dialect attribute parsing/printing through the dialect base settings.

## Risks
The empty assembly format and self-typed parameter mean parser/printer behavior is largely generated and tied to the typed attr interface. Incorrect use on globals could defer validation because global type/value compatibility is intentionally broad in the op description.

## Test/build signals
Signals include successful TableGen generation of attrdef declarations/definitions, C++ compilation of MLProgram attribute users, and textual MLIR parser/printer tests for `#ml_program.extern<...>` style usage on globals.
