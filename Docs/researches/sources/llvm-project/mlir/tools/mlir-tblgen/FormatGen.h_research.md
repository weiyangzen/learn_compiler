# Research: sources/llvm-project/mlir/tools/mlir-tblgen/FormatGen.h

## Purpose
`FormatGen.h` declares the shared token, lexer, element, directive, optional-group, and parser abstractions used to implement MLIR custom assembly format generators.

## Important APIs/Data Structures
`FormatToken` represents lexical tokens and defines the common keyword and punctuation vocabulary. `FormatLexer` exposes `lexToken` and diagnostic helpers. `FormatElement` is the polymorphic base for `LiteralElement`, `StringElement`, `VariableElement`, `WhitespaceElement`, `DirectiveElement`, and `OptionalElement`. Directive specializations include `CustomDirective`, `RefDirective`, and vector directive support. `FormatParser` is the abstract base that owns allocated elements and delegates format-specific variable/directive parsing and verification to subclasses.

## Control Flow
The header defines the parser framework shape: callers instantiate a subclass, call `parse`, and receive a vector of `FormatElement *` on success. Subclasses implement virtual hooks for variable parsing, directive parsing, whole-format verification, custom directive argument verification, optional-group verification, and `qualified` marking.

## Dependencies
The file includes MLIR LLVM support aliases, LLVM `StringRef`, `StringSet`, allocator and command-line support, `SMLoc`, and standard `vector`. It forward-declares `llvm::SourceMgr`.

## Integration Points
`AttrOrTypeFormatGen.cpp` uses these classes directly. Operation format generation files outside this work item use the same base model. The utilities `shouldEmitSpaceBefore`, `canFormatStringAsKeyword`, and `isValidLiteral` are shared by format printers and enum support.

## Risks
This is a foundational internal API: adding token kinds, directive kinds, or parser contexts can affect multiple generators. The allocator is implemented as `std::vector<std::unique_ptr<FormatElement>>` rather than the commented bump allocator, so element lifetime is bound to the parser object. `FormatElement *` results must not outlive the parser-owned storage unless moved into an owning structure with compatible lifetime assumptions.

## Test/Build Signals
Compilation of all format generators is the build signal. Behavioral coverage comes from generated op and attr/type assembly format tests plus enum keyword/literal validation tests.
