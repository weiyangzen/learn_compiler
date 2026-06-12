# Research: sources/llvm-project/mlir/test/python/rewrite.py

## Purpose
This Python test validates the MLIR Python rewrite API. It covers normal rewrite patterns, greedy rewrite configuration, strictness and region simplification enums, constant CSE behavior, type conversion setup, conversion patterns, conversion targets, and partial conversion failure diagnostics.

## Important APIs/data structures
- `RewritePatternSet`, `patterns.add`, `patterns.add_conversion`, and `freeze()` define rewrite/conversion pattern collections.
- `apply_patterns_and_fold_greedily`, `walk_and_apply_patterns`, and `apply_partial_conversion` execute rewrites.
- `GreedyRewriteConfig`, `GreedyRewriteStrictness`, `GreedySimplifyRegionLevel`, and `ConversionConfig` expose rewrite options.
- `TypeConverter` maps integer types to SMT integer types in the conversion test.
- `ConversionTarget` marks SMT dialect legal and selected arith ops illegal.

## Control flow
The first test rewrites `arith.addi` to `arith.muli` and `arith.constant 1` to `2`, then exercises both greedy and walking application. Config tests set and read individual option fields and enum values. The conversion test builds arith-to-SMT patterns, runs partial conversion with materializations disabled, verifies inserted casts, then repeats without config to confirm unresolved materialization failure.

## Dependencies
It imports `mlir.ir`, `mlir.passmanager`, `mlir.dialects.builtin`, `mlir.dialects.arith`, and `mlir.rewrite`; the conversion test additionally imports `mlir.dialects.smt`. It relies on generated op adaptor classes such as `arith.AddIOpAdaptor` and `arith.ConstantOp`.

## Integration points
The file bridges Python callbacks to the native pattern rewrite driver and dialect conversion framework. It validates that Python rewriter insertion points, `replace_op`, op classes, adaptors, type converters, conversion targets, and materialization policies behave consistently with MLIR C++ infrastructure.

## Risks
Callback return conventions are subtle: returning `True` signals a failed match in the simple constant rewrite. Output checks are sensitive to canonical names and constant CSE behavior. The conversion test depends on SMT dialect Python bindings and generated adaptor classes being present.

## Test/build signals
The `# RUN` line executes the script with `%PYTHON` and FileCheck. Signals include rewritten `arith.muli`, changed constants, config getter output, enum string output, CSE/non-CSE differences, generated SMT ops, unrealized conversion casts, and the expected partial conversion failure message.
