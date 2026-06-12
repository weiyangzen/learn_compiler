# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-properties-predicates.td

## Purpose
This file verifies property predicate generation for MLIR operations. It focuses on confined properties, optional properties, default-valued properties, arrays, nested property compositions, verifier reuse, and omission of unconstrained properties.

## Important APIs/Data Structures
The file defines `NonNegativeI64Prop` as a `ConfinedProp<I64Prop, CPred<"$_self >= 0">>`, a reusable `NonEmptyArray<Property p>` over `ArrayProp<p>`, and `OpWithPredicates` with scalar, optional, defaulted, constrained, array, nested-array, optional nested-array, and unconstrained properties.

## Control Flow
`mlir-tblgen -gen-op-defs` emits local property constraint helper functions, then uses them from adaptor verification and `verifyInvariantsImpl`. Checks confirm optional predicates are guarded by `has_value`, array predicates use `llvm::all_of`, defaulted and scalar predicates are uniqued, and unconstrained properties do not generate verifier code.

## Dependencies
The file includes `mlir/IR/Constraints.td`, `mlir/IR/EnumAttr.td`, `mlir/IR/OpBase.td`, and `mlir/IR/Properties.td`. It depends on property storage/interface conversions, confined predicate composition, and generated operation invariant verification.

## Integration Points
This is a generator-level integration test for the newer properties system. It protects how property constraints become C++ verification logic for both adaptors and concrete ops.

## Risks
Predicate output is sensitive to generated helper naming and exact C++ expression structure. There is also a typo-like `CHECX-NEXT` comment that does not act as a FileCheck directive, so that specific adjacent-line expectation is not enforced.

## Test/Build Signals
The run line is `mlir-tblgen -gen-op-defs -I %S/../../include %s | FileCheck %s`. Passing means property predicate helpers and verification calls are emitted as expected.
