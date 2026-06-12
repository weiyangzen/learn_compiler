# Research: sources/llvm-project/mlir/test/python/integration/dialects/transform.py

## Purpose

`integration/dialects/transform.py` tests end-to-end Python transform script construction and application to payload IR.

## Important APIs/Data Structures

Important APIs include `PassManager`, transform helpers `get_parent_op`, `apply_patterns_canonicalization`, `apply_cse`, `any_op_t`, structured `structured_match`, loop `loop_unroll`, extras `named_sequence` and `apply_patterns`, plus `scf`, `pdl`, `func`, `arith`, `linalg`, and builtin module builders.

## Control Flow

The module helper builds payload IR and transform IR together. `test_named_sequence` constructs named transform sequences that match linalg ops and unroll loops. `test_apply_patterns` inserts apply-patterns regions and runs canonicalization/CSE style transform ops, then prints the resulting module.

## Dependencies

Dependencies are MLIR context/location/module classes, `PassManager`, dialects `scf`, `pdl`, `func`, `arith`, `linalg`, transform helpers, and `mlir.extras.types`.

## Integration Points

This file validates that Python transform extras are not just printable but usable in integration-style transform modules alongside payload IR.

## Risks

The test depends on transform script symbol naming, payload matching, and pass pipeline behavior. Changes in linalg or loop IR printing can affect checks.

## Test/Build Signals

The lit command captures stdout/stderr through FileCheck; labels validate named sequence and apply-pattern transform behavior.
