# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/incorrect-constant-caching.ll

## Purpose
This regression test guards against incorrectly reusing cached imported constants across distinct aggregate initializer elements.

## Important APIs/Data Structures
It defines string constants, a struct `{i32, ptr}`, and a global array of two structs whose pointer fields are distinct GEP constant expressions. Expected MLIR builds each struct element with its own constants, addressof, GEP, undef, and insertvalue chain.

## Control Flow
There is no executable control flow. The global initializer region is the test subject.

## Dependencies
It depends on `mlir-translate --import-llvm`, FileCheck, and the constant-expression importer cache.

## Integration Points
Constant caching is used throughout global initializer import. This test ensures cache keys include enough context to avoid value aliasing across aggregate elements.

## Risks
Bad caching can silently point multiple aggregate fields at the wrong string or GEP. Because the resulting MLIR may still verify, FileCheck DAG coverage is important.

## Test/Build Signals
Passing checks show separate constants/addressof/GEP construction for `@str0` and `@str1`.
