# Research: sources/llvm-project/orc-rt/include/orc-rt/Endian.h

## Purpose
Provides endian-aware integral read and write helpers.

## Important APIs/Data Structures
Defines `endian_read<T>` and `endian_write<T>` templates constrained to integral types. Uses `orc_rt::endian::native` and `orc_rt::byteswap`.

## Control Flow
Reads copy bytes into an integral value, byteswap when requested endianness differs from native, and return the value. Writes byteswap first when needed, then copy to destination.

## Dependencies
Depends on `bit.h`, `<cstring>`, and `<type_traits>`.

## Integration Points
Used by serialization or binary data code that must be portable across target endianness.

## Risks
Only integral types are accepted. The functions assume the provided source/destination has at least `sizeof(T)` bytes. Endianness correctness depends on `bit.h`.

## Test/Build Signals
Unit tests should cover little/native and swapped reads/writes for multiple integral sizes.
