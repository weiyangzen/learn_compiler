# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/control-flow.ll

## Purpose
This LLVM IR fixture tests CFG import for the MLIR LLVM IR importer. It is scoped to branches, block arguments, switches, dominance-sensitive block order, and switch successor values, and its FileCheck expectations document the MLIR LLVM dialect form that should be produced.

## Important APIs and Data Structures
The source-level API surface is the LLVM IR accepted by `mlir-translate -import-llvm`. Important data structures in this file include functions/declarations `dominance_order`, `block_argument`, `simple_switch`, `switch_args`, globals none found, and named types none found. The expected MLIR output is described with check prefixes `CHECK`, `CHECK-LABEL`, `CHECK-SAME`, with emphasis on translation from LLVM basic blocks and PHI-like edges into MLIR regions and block arguments.

## Control Flow
LIT drives the file through the RUN commands: `mlir-translate -import-llvm -split-input-file %s | FileCheck %s`. Inside the fixture, control flow is intentionally small and pattern-oriented: each split input chunk isolates one importer behavior, then `FileCheck` anchors labels, attributes, operations, or diagnostics so regressions are localized to the relevant LLVM construct.

## Dependencies
The file depends on `mlir-translate`, the LLVM IR parser, the MLIR LLVM dialect importer, and `FileCheck`. Any options in the RUN line, such as split-input processing, debug-info printing, generic operation printing, diagnostic verification, or importer feature flags, are part of the tested contract.

## Integration Points
This fixture integrates with the MLIR target import test suite rather than runtime execution. It exercises the boundary where textual LLVM IR is converted into MLIR modules, functions, attributes, block arguments, metadata attributes, and LLVM dialect operations consumed by later MLIR passes.

## Risks
The main risk is semantic drift between LLVM IR syntax and MLIR LLVM dialect attributes or operations. Changes to parser defaults, metadata canonicalization, symbol naming, cache keys, or printer formatting can break these checks even when high-level behavior appears unchanged. For negative tests, diagnostic wording and location stability are also part of the risk surface.

## Test and Build Signals
The primary signal is a passing LIT invocation of this file. The fixture has 109 lines and runs through `control-flow.ll` with the listed RUN command(s); success means the importer produced MLIR matching the specified FileCheck patterns or, for negative cases, produced the expected diagnostics.
