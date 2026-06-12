# Research: sources/llvm-project/mlir/test/python/dialects/transform_pattern_descriptor_op_interface.py

## Purpose

`transform_pattern_descriptor_op_interface.py` tests Python-defined pattern descriptor ops that contribute rewrite patterns to `transform.apply_patterns`.

## Important APIs/Data Structures

It defines `MyPatternDescriptors`, `SubiAddiRewritePatternOp`, and a `PatternDescriptorOpInterfaceFallbackModel` whose `populate_patterns` method fills a `rewrite.RewritePatternSet`. It also uses transform named sequences, structured matching, `ApplyPatternsOp`, and Python rewrite APIs.

## Control Flow

The runner loads the custom dialect, emits a payload with arithmetic operations, builds a transform schedule, inserts the custom pattern descriptor inside `apply_patterns`, applies the sequence, and prints the transformed payload.

## Dependencies

Dependencies are `contextlib.contextmanager`, `mlir.ir`, `mlir.rewrite`, dialects `transform`, `func`, `arith`, `ext`, and transform structured helpers.

## Integration Points

The file validates the handoff from transform dialect pattern descriptor interfaces to Python rewrite pattern sets, a key extension point for scripted pattern application.

## Risks

Interface registration must happen before op use, and rewrite patterns must match payload operation names/types exactly. A missing pattern population hook would still emit transform IR but fail to transform payload IR.

## Test/Build Signals

The `env PYTHONUNBUFFERED=1 %PYTHON %s 2>&1 | FileCheck %s` line captures interpreter diagnostics and rewritten payload output; the label checks the custom add-pattern path.
