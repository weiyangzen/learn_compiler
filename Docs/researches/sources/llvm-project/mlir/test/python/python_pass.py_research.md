# Research: sources/llvm-project/mlir/test/python/python_pass.py

## Purpose
This Python test validates registering and running Python-callable passes through the MLIR Python `PassManager`. It also checks that a Python pass can apply frozen PDL rewrite patterns and that Python code can signal pass failure back to the pass manager.

## Important APIs/data structures
- `pdl.pattern`, `pdl.rewrite`, `PDLModule`, and `freeze()` define and package a PDL rewrite module.
- `PassManager.add` accepts both a bare function and a callable object with an explicit display name.
- `apply_patterns_and_fold_greedily` applies frozen PDL patterns inside the custom pass.
- The pass callback signature is `(op, pass_)`; `pass_.signal_pass_failure()` marks the pass as failed.

## Control flow
`make_pdl_module` builds a PDL module that rewrites `arith.addi` on `i64` operands into `arith.muli`. `testCustomPass` freezes that module, parses a small function, constructs an `any` pass manager, and adds three passes: a logging Python function, a callable object that applies the PDL rewrite, and the native `convert-arith-to-llvm` pass. It then creates a second pass manager with a failing Python callback and verifies that execution raises a pipeline failure.

## Dependencies
The test imports `mlir.ir`, `mlir.passmanager`, `mlir.dialects.builtin`, `mlir.dialects.pdl`, and `mlir.rewrite`. It depends on the arith-to-LLVM conversion pass being registered and on stderr/stdout behavior being visible to FileCheck.

## Integration points
This file connects Python callback registration to the native pass infrastructure. It also links Python-built PDL IR, frozen PDL bytecode/pattern state, greedy rewrite application, IR printing after named passes, and native conversion passes in a single pipeline.

## Risks
Callback names affect IR dump labels, so changing `PassManager.add` naming behavior can break checks. The test assumes the PDL rewrite is legal and greedy rewrite application mutates the module before native conversion. Failure signaling must convert to a Python exception with the expected message.

## Test/build signals
The lit line runs the script through `%PYTHON` and `FileCheck`. Expected signals include the custom pass log, dump labels for `custom_pass_1`, `CustomPass2`, and `ArithToLLVMConversionPass`, the presence of `arith.muli` and `llvm.mul`, and a caught pipeline failure.
