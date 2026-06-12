# Research: sources/llvm-project/mlir/unittests/IR/OperationSupportTest.cpp

## Purpose
This file tests core operation support utilities: operand storage mutation, operation ordering, printing, named attribute lists, default attributes, operation equivalence, clone result-type override, and repeated-value/type ranges.

## Important APIs/Data Structures
Important APIs include `Operation::create`, `setOperands`, `eraseOperands`, `MutableOperandRange`, `Block::verifyOpOrder`, `Operation::isBeforeInBlock`, `OpPrintingFlags`, `NamedAttrList`, `OperationEquivalence::computeHash`, `Operation::CloneOptions`, `TypeRange`, and `ValueRange`.

## Control Flow
A helper creates unregistered operations. Tests mutate operand lists by assignment/range/clear, insert operations until order recomputation is needed, print operations via `formatv` and named-location prefix flags, append/assign named attributes, create test dialect ops with default attrs, compare hashes under ignore flags, clone with different result types, and wrap `llvm::Repeated` ranges.

## Dependencies
Dependencies include operation support, builders, builtin types, LLVM bit vectors/repeated/formatting, generated test dialect ops, and gtest.

## Integration Points
This validates low-level IR behavior used by builders, rewrites, cloning, printing, equivalence/canonicalization, and range abstractions.

## Risks
Some tests use unregistered operations and manual destruction, so ownership errors would be severe. Hash tests depend on `OperationEquivalence` flag semantics.

## Test/Build Signals
Passing tests signal stable operand mutation APIs, valid block order maintenance, operation printing behavior, attribute-list duplicate handling, default property/attribute population, equivalence ignore flags, clone result remapping, and repeated range adaptation.
