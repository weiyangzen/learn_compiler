# Research: sources/rust/tests/ui/debuginfo/sroa-fragment-debuginfo.rs

## Purpose
This build-pass test ensures Scalar Replacement of Aggregates does not create zero-sized DWARF fragments that trigger LLVM assertions.

## Important APIs/Data Structures
`ExtraSlice<'input>` pairs a slice with a `u32`. `ZstSlice<'input>` pairs a slice with zero-sized `Zst`. Exported `extra` and `zst` functions construct those aggregates.

## Control Flow
Each `#[no_mangle]` function receives a byte slice and constructs a local aggregate. The values are unused; the focus is variable/fragments debuginfo.

## Dependencies
It compiles as a library with `-g`, MIR SROA enabled, MIR opt level 0, and `-Cno-prepopulate-passes`.

## Integration Points
The test targets MIR aggregate splitting, LLVM debug fragments, ZST layout, and exported function codegen.

## Risks
Removing the ZST field or changing the optimization flags could stop exercising the zero-sized fragment path.

## Test/Build Signals
Expected signal is successful compilation without LLVM assertions.
