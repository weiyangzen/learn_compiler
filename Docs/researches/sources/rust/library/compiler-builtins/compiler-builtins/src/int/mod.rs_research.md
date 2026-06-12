# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/mod.rs

## Purpose
Defines the integer builtin module tree for compiler-builtins.

## Important APIs/Data Structures
The file declares submodules: `addsub`, `bswap`, `leading_zeros`, `mul`, `sdiv`, `shift`, `specialized_div_rem`, `trailing_zeros`, and `udiv`.

## Control Flow
There is no runtime control flow. Compilation includes the listed modules so their `intrinsics!` definitions and helper functions become part of the crate.

## Dependencies
Depends on the corresponding sibling Rust files and the crate-level macro/support infrastructure.

## Integration Points
Imported by `lib.rs` as `pub mod int`, making integer compiler runtime symbols available from the crate.

## Risks
Adding/removing modules changes exported builtin availability. Module order can matter if macros or imports assume previous declarations, so edits should be conservative.

## Test/Build Signals
A full crate build should compile all integer modules. Symbol-list tests should confirm expected integer builtins remain available.
