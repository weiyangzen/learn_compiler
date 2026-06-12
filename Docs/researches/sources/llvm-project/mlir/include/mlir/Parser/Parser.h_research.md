# Research: sources/llvm-project/mlir/include/mlir/Parser/Parser.h

## Purpose
This header defines the public MLIR parser entry points for files, source managers, and strings. It also provides templated helpers that parse into a requested top-level container operation when the source contains multiple top-level operations.

## Important APIs/Data Structures
- `parseSourceFile` overloads parse from `llvm::SourceMgr`, shared `SourceMgr`, filename, and filename plus source manager into a `Block`.
- `parseSourceString` parses in-memory MLIR text into a `Block`.
- Templated `parseSourceFile<ContainerOpT>` and `parseSourceString<ContainerOpT>` return `OwningOpRef<ContainerOpT>`.
- `detail::constructContainerOpForParserIfNecessary` either extracts a single parsed container op or builds a new one around parsed operations.

## Control Flow
Non-templated parse functions append parsed operations into a supplied block and optionally return the source file location. Templated functions parse into a temporary block, then either remove and return a single matching top-level op or create a new container op with one region and one block, splice parsed operations into it, and verify invariants.

## Dependencies
The header depends on `AsmState` for `ParserConfig`, IR builders, `OwningOpRef`, blocks, operations, source managers, and LLVM string/diagnostic support. The container helper requires `ContainerOpT` to have one region and either no terminator or a single-block implicit terminator, unless the requested type is raw `Operation *`.

## Integration Points
Tools such as `mlir-opt`, tests, and dialect-specific parsers call these APIs to load textual MLIR. Shared `SourceMgr` overloads integrate with workflows that keep input buffers alive to avoid copying large resources into `MLIRContext`.

## Risks
When parsing as raw `Operation *`, sources with multiple top-level operations are rejected. For typed containers, the generated wrapper must verify after splicing, so invalid containment produces a null `OwningOpRef`. Source manager lifetime matters when using APIs that allow parsed IR to reference input buffers.

## Test/Build Signals
Parser tests should cover single top-level op extraction, wrapper construction around multiple ops, source-string locations, filename/source manager overloads, shared source manager lifetimes, and failure diagnostics. Build signals come from tools and dialect tests including this public parser header.
