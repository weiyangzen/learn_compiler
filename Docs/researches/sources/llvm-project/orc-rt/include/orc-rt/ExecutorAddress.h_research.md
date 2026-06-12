# Research: sources/llvm-project/orc-rt/include/orc-rt/ExecutorAddress.h

## Purpose
Represents executor-process addresses and address ranges as portable integer values.

## Important APIs/Data Structures
Defines `ExecutorAddrDiff`, `ExecutorAddr`, pointer wrap/unwrap helpers, tag/untag functors, arithmetic/comparison operators, `ExecutorAddrRange`, and `std::hash<ExecutorAddr>`.

## Control Flow
Addresses convert to/from pointers through configurable wrappers. Ranges compute size, containment, overlap, and spans. Arithmetic adjusts the stored `uint64_t` address value.

## Dependencies
Depends on `span.h`, `<cassert>`, `<cstdint>`, `<functional>`, and `<type_traits>`.

## Integration Points
Used by serialization and SPS alloc-action code to pass function pointers and memory addresses between executor and controller.

## Risks
`ExecutorAddr::operator--(int)` returns `ExecutorAddr(Addr++)`, which increments instead of decrementing. Pointer conversions assert that `uint64_t` fits in `uintptr_t`. Tagging assumes available unused pointer bits.

## Test/Build Signals
Unit tests should cover pointer round trips, range containment, arithmetic, hash use, and postfix increment/decrement behavior.
