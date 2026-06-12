# Research: sources/llvm-project/mlir/include/mlir/IR/ValueRange.h

## Purpose
Defines range adapters for operands, mutable operands, results, and generic value sequences without requiring temporary vectors.

## Important APIs and Data Structures
`OperandRange`, `OperandRangeRange`, `MutableOperandRange`, `MutableOperandRangeRange`, `ResultRange`, `ResultRange::UseIterator`, and `ValueRange` are the key types. They expose type ranges, subrange splitting using segment attributes, mutable operand append/assign/erase/clear, result use replacement, and generic borrowed value storage through pointer unions and repeated values.

## Control Flow
Indexed accessor ranges compute element values from stored bases. Mutable operand operations update the owning operation's operand storage and any tracked segment attributes. Result replacement iterates each result's uses and retargets them to matching replacement values. Variadic-of-variadic helpers split and rejoin contiguous operand groups.

## Dependencies
Depends on builtin attributes, `Types.h`, `Value.h`, LLVM pointer-union, repeated-value, sequence utilities, and optional values.

## Integration Points
Generated operation classes use these ranges for operand/result accessors. Rewriters, builders, interfaces, and verifiers use them to handle variadic and segmented operands uniformly.

## Risks
Ranges often borrow operation storage or caller arrays; lifetime must exceed range use. Segment attributes must stay synchronized with operand mutations. Replacement requires replacement value counts to match result counts.

## Test and Build Signals
Tests should cover operand/result range indexing, type ranges, segment splitting, mutable operand segment updates, result use iteration/replacement, repeated values, and construction from block arguments or initializer lists.
