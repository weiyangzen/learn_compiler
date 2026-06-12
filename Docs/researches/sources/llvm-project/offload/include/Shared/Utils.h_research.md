# Research: sources/llvm-project/offload/include/Shared/Utils.h

## Purpose
This header provides simple pointer arithmetic helpers shared by host and device-oriented runtime code.

## Important APIs and Data Structures
It defines `utils::getPtrDiff<Ty>(End, Begin)` and `utils::advancePtr<Ty1, Ty2>(Ptr, Offset)`.

## Control Flow
`getPtrDiff` casts both pointers to `const Ty *` and subtracts them. `advancePtr` casts through `char *` to advance by bytes and returns the original pointer type.

## Dependencies
It depends only on `<stdint.h>` and C++ casts.

## Integration Points
Mapping, transfer, or descriptor code can use these helpers to avoid repeated raw pointer arithmetic.

## Risks
Pointer subtraction is only well-defined within the same array/object range after casting. `advancePtr` drops constness internally, so callers must use it carefully with const-qualified data.

## Test and Build Signals
Compile-time inclusion and data mapping tests involving offsets indirectly validate these helpers.
