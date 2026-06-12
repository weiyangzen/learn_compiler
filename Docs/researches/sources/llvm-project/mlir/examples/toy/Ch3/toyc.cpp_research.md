# Research: sources/llvm-project/mlir/examples/toy/Ch3/toyc.cpp

## Purpose
Defines the Ch3 Toy compiler driver, extending Ch2 with optional canonicalization/optimization through MLIR's pass manager.

## Important APIs/Data Structures
- Adds `-opt` command-line flag to enable optimizations.
- Splits MLIR loading into `loadMLIR(SourceMgr &, MLIRContext &, OwningOpRef<ModuleOp> &)`, shared by Toy and MLIR input paths.
- Uses `SourceMgrDiagnosticHandler` for MLIR diagnostics.
- Creates `mlir::PassManager`, applies pass-manager CLI options, and adds nested `createCanonicalizerPass()` on `mlir::toy::FuncOp`.

## Control Flow
`dumpMLIR()` loads the Toy dialect, loads or generates a module, optionally runs the canonicalizer pipeline when `-opt` is set, then dumps the module. AST dumping remains Toy-source-only. `main()` registers asm printer, context, and pass-manager command-line options before dispatch.

## Dependencies
Depends on Ch3 Toy front-end/dialect/codegen headers, MLIR diagnostics, verifier, parser, pass manager, transforms, source manager, and LLVM command-line/memory-buffer utilities.

## Integration Points
Works with `ToyCombine.cpp` and `Ops.td` canonicalizer hooks: `-opt` activates the patterns registered on reshape and transpose. It remains the main bridge between source input, generated/parsed MLIR, and optimization output.

## Risks
The pass pipeline is hard-coded to a nested canonicalizer under `toy.func`, so module-level patterns would not run unless added separately. Pass-manager CLI option failures return `4`. As in Ch2, stream choice and filename suffix/input-kind behavior matter for tests.

## Test/Build Signals
Signals include `toyc-ch3 -emit=mlir input.toy` matching Ch2-style output and `toyc-ch3 -emit=mlir -opt input.toy` simplifying redundant transpose/reshape patterns. Pass manager options should parse after `registerPassManagerCLOptions()`.
