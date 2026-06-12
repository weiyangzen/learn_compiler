# Research: sources/llvm-project/mlir/lib/AsmParser/Parser.cpp

## Purpose
`Parser.cpp` implements the main MLIR textual operation parser. It provides shared token/error utilities, code-completion hooks, SSA/block resolution, generic and custom operation parsing, region/block parsing, top-level alias/resource metadata parsing, and the public `parseAsmSourceFile` entry point.

## Important APIs/data structures
- Base `Parser` utilities parse comma-separated lists, tokens, strings, integers, floats, keywords, resources, and emit diagnostics.
- `OperationParser` subclasses `Parser` and owns SSA scopes, block maps, forward references, deferred location aliases, an `OpBuilder`, and the synthetic top-level operation.
- `IsolatedSSANameScope` tracks SSA definitions per nested scope and supports isolated regions.
- Forward reference support uses placeholder `builtin.unrealized_conversion_cast` operations and later refines them to real SSA values.
- `CustomOpAsmParser` subclasses `AsmParserImpl<OpAsmParser>` to expose operation-specific custom parsing callbacks.
- `TopLevelOperationParser` handles operation streams, `#` attribute aliases, `!` type aliases, and file metadata dictionaries.
- `ParsedResourceEntry` adapts parsed metadata entries to `AsmParsedResourceEntry`.

## Control Flow
Parsing starts in `parseAsmSourceFile`, which constructs `ParserState` and a `TopLevelOperationParser`. The top-level parser creates a temporary `ModuleOp`, parses aliases/metadata/operations until EOF, finalizes `OperationParser`, then splices parsed operations into the caller-provided block. Each operation optionally parses result names, then dispatches to custom form for bare identifiers/keywords or generic form for quoted names. Generic operations parse operands, successors, properties, regions, attributes, and function type; custom operations call the registered op or dialect parse hook through `CustomOpAsmParser`. Regions push SSA scopes, parse entry blocks and later blocks, then require all block forward references to be resolved when scopes pop.

## Dependencies
This file depends on `Parser.h`, `AsmParserImpl.h`, public parser/code-completion/state APIs, core IR classes, dialect/operation interfaces, verifier, locations, regions, values, affine support, LLVM source manager, pretty stack trace, endian/alignment helpers, and many LLVM containers.

## Integration Points
It is the integration hub for lexer tokens, type/attribute/affine/location parsers, dialect custom parsers, operation assembly interfaces, `AsmParserState`, resource parsers, code completion contexts, verifier, and MLIR tools that call `parseAsmSourceFile`. The default dialect stack is updated around custom operation parsing so nested regions can use elided operation names.

## Risks
Forward references are complex: unresolved SSA placeholders and blocks must be cleaned up and diagnosed deterministically. Parser-state hooks must be balanced around operations and regions. Generic operation property parsing has compatibility behavior for inherent attributes, which can affect diagnostics. Custom parser failures, emitted diagnostics, and operation creation must be distinguished to avoid double reporting or invalid IR. File metadata resource parsing must validate blob alignment and value kinds correctly.

## Test/build signals
The file is built into `MLIRAsmParser`. Strong behavioral signals include generic/custom op parsing, result group binding, SSA forward references, isolated region scoping, undefined block diagnostics, trailing/deferred locations, alias definitions, resource metadata, code completion, verifier-on-parse behavior, and public `parseAsmSourceFile` callers in MLIR parser tests.
