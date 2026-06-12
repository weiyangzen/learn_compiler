# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/LLVMTypeSyntax.cpp

## Purpose

This file implements custom assembly parsing and printing for MLIR LLVM dialect types. It provides compact LLVM type syntax such as `ptr`, `func`, `array`, `struct`, `target`, and primitive LLVM keywords without repeatedly printing the `!llvm` dialect prefix inside nested compatible types.

The most important special case is recursive or mutually referring LLVM struct types. The file uses MLIR cyclic parse/print support to avoid infinite recursion while still showing identified struct names and bodies where legal.

## Important APIs/data structures

- `dispatchPrint(AsmPrinter &, Type)` prints compatible nested LLVM types through LLVM's custom syntax and falls back to normal MLIR type printing for other types.
- `getTypeKeyword(Type)` maps LLVM dialect type classes to syntax keywords such as `void`, `ptr`, `array`, `struct`, `target`, and `x86_amx`.
- `LLVMStructType::print(AsmPrinter &) const` prints identified, opaque, packed, and literal structs while detecting cyclic references.
- `mlir::LLVM::detail::printType(Type, AsmPrinter &)` is the dialect-level type printer used by `LLVMDialect::printType`.
- `trySetStructBody` validates and installs an identified struct body during parsing.
- `LLVMStructType::parse(AsmParser &)` parses literal, identified, packed, opaque, and recursive struct spellings.
- `dispatchParse(AsmParser &, bool allowAny)` first attempts a full MLIR type parse and then falls back to LLVM shorthand keywords.
- `mlir::LLVM::detail::parseType(DialectAsmParser &)` is the dialect-level type parser.
- `LLVM::parsePrettyLLVMType` and `LLVM::printPrettyLLVMType` expose nested pretty parsing/printing helpers used by other LLVM type definitions.

## Control Flow

Printing starts in `detail::printType`. It emits a keyword from `getTypeKeyword`, then delegates to the type-specific `print` method for parameterized LLVM types: pointers, arrays, functions, target extension types, and structs. Primitive keyword-only types do not need a suffix.

Nested printing goes through `dispatchPrint`. If the nested type is LLVM-compatible and not one of the built-in MLIR types whose normal spelling is already concise, it recursively uses LLVM custom type printing. Otherwise it calls `printer.printType`.

Struct printing opens `struct<...>`, optionally emits an escaped identified name, and asks `AsmPrinter` whether this type is already being printed cyclically. If it is a recursive reference, printing stops at the name. Otherwise it prints `opaque`, optional `packed`, and the body type list.

Parsing starts in `detail::parseType`, which calls `dispatchParse` with `allowAny=false` so the outer dialect type must begin with a supported LLVM keyword. `dispatchParse` first tries `parseOptionalType`; this allows nested full MLIR types, including explicit `!llvm` types. If no full type is found, it parses an LLVM keyword and dispatches to the matching type parser or constructor.

Struct parsing handles several forms. A bare identified `struct<"name">` is only accepted as a recursive reference when cyclic parsing says the name is already on the parse stack. `struct<"name", opaque>` creates or validates an opaque identified type. Defined structs parse optional `packed`, a parenthesized list of recursively parsed subtypes, and then either create a literal struct or set the body of the identified struct.

## Dependencies

The file depends on `LLVMTypes.h` for LLVM type classes and helper declarations, MLIR builders and dialect implementation support for `AsmParser`, `AsmPrinter`, `DialectAsmParser`, and cyclic parse/print handles, plus LLVM string and type-switch utilities.

The parser delegates to type-specific parse routines implemented or generated elsewhere, including `LLVMFunctionType::parse`, `LLVMPointerType::parse`, `LLVMArrayType::parse`, and `LLVMTargetExtType::parse`. It also depends on `isCompatibleType` and `isCompatibleOuterType` from the LLVM type implementation.

## Integration Points

This file is the custom assembly boundary for LLVM dialect types. `LLVMDialect::parseType` and `LLVMDialect::printType` in `LLVMTypes.cpp` call into `detail::parseType` and `detail::printType`.

Other custom parsers and printers in the LLVM dialect use `parsePrettyLLVMType` and `printPrettyLLVMType` so function signatures, array elements, pointer-like types, target extension parameters, and struct bodies share consistent nested type syntax.

The cyclic parsing and printing hooks integrate with MLIR's assembly infrastructure to support recursive identified structs without requiring a separate textual declaration pass.

## Risks

- The short keyword table must stay synchronized with the LLVM dialect type set. Adding a new LLVM type without updating `getTypeKeyword` and `dispatchParse` would make custom assembly incomplete.
- Recursive struct handling depends on correct use of `tryStartCyclicParse` and `tryStartCyclicPrint`. Incorrect stack management would either reject legal recursive structs or recurse forever.
- A bare identified struct without a body is intentionally accepted only in recursive contexts. Relaxing this could allow unresolved opaque-like declarations that conflict with later body setting.
- `trySetStructBody` rejects invalid element types and repeated incompatible bodies. Any caller that creates identified structs through another path must preserve the same invariant.
- `dispatchParse` allows full MLIR types inside nested LLVM-compatible types. This is necessary for compatibility but means compatibility checks must still run after parsing.

## Test/build signals

Useful tests are LLVM dialect parser/printer round trips for primitive keywords, pointer, array, function, target extension, literal struct, identified struct, packed struct, opaque struct, self-recursive struct, and mutually recursive struct spellings. Negative tests should cover unknown LLVM keywords, invalid struct element types, anonymous opaque structs, incompatible identified struct redefinitions, and bare non-recursive identified structs.

Build signals include successful compilation of the LLVM dialect IR library and table-generated type parse/print declarations matching the custom hooks. Assembly round-trip stability is the main behavioral signal because this file has no standalone runtime entry point.
