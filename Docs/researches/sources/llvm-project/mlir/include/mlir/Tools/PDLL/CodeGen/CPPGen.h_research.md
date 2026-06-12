# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/CodeGen/CPPGen.h

## Purpose

`CPPGen.h` declares the PDLL-to-C++ emission entry point. It converts a parsed PDLL AST plus generated PDL MLIR module into C++ pattern code written to a stream.

## Important APIs and Data Structures

- `codegenPDLLToCPP(const ast::Module &, ModuleOp, raw_ostream &)` is the only public API.
- `ast::Module` is the parsed source representation.
- `ModuleOp` provides the MLIR/PDL form to use during emission.
- `raw_ostream` receives generated C++ text.

## Control Flow

Callers first parse PDLL into `ast::Module` and usually lower it to a `ModuleOp`. They then invoke `codegenPDLLToCPP`, which emits C++ pattern support to the supplied stream. This header only declares the boundary; implementation details live in the corresponding source file.

## Dependencies

The header depends on MLIR support aliases, `mlir::ModuleOp`, `pdll::ast::Module`, and LLVM stream support through `raw_ostream`.

## Integration Points

It sits after the parser and MLIR generator in the PDLL tool pipeline. It is consumed by PDLL tools that need native C++ output rather than only MLIR PDL output.

## Risks

The API assumes the AST module and `ModuleOp` are consistent views of the same PDLL source. Passing a mismatched module pair can produce confusing generated code. Stream errors are not reflected in the signature, so callers must manage output lifetime and diagnostics externally.

## Test and Build Signals

Signals include successful compilation of PDLL codegen users, FileCheck tests over generated C++ output, and round-trip tests where parsed PDLL produces a valid `ModuleOp` and matching C++ matcher/rewrite code.
