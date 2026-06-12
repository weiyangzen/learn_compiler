# Research: sources/llvm-project/openmp/libompd/src/TargetValue.cpp

## Purpose

`TargetValue.cpp` implements the target-memory introspection layer used by libompd. It lets OMPD routines describe paths through target symbols, pointers, structs, arrays, bitfields, base values, and strings while all actual memory and symbol access goes through debugger-supplied OMPD callbacks.

## Important APIs/Data Structures

- Static state: `TValue::callbacks` and `TValue::type_sizes`.
- `ompd_sizeof()` maps OMPD primitive type enums to byte sizes from `TValue::type_sizes`.
- `TTypeFactory::getType()` caches `TType` objects by address-space context and type name.
- `TType` methods resolve and cache target type size, field offsets, field sizes, and bitfield masks via generated symbols.
- `TValue` methods implement symbol construction, address construction, `cast()`, pointer `dereference()`, `getAddress()`, `getRawValue()`, `getString()`, `access()`, `check()`, `getArrayElement()`, and `getPtrArrayElement()`.
- `TBaseValue` implements typed raw reads plus debugger target-to-host conversion.

## Control Flow

Type metadata is discovered lazily. `TType::getSize()` looks up `ompd_sizeof__<type>`, `getElementOffset()` looks up `ompd_access__<type>__<field>`, `getElementSize()` looks up `ompd_sizeof__<type>__<field>`, and `getBitfieldMask()` looks up `ompd_bitfield__<type>__<field>`. Each lookup reads the target value through callbacks and converts it to host representation before caching it.

A `TValue` starts from either a target symbol name or an address. Calls such as `.cast("kmp_base_info_t").access("th_team").cast("kmp_team_p", 1).access("t")` mutate or return value objects that update type, pointer level, field size, and address. Dereference reads a target pointer, converts it to host endianness, and marks null pointers unsupported. Base reads call `read_memory()` and then `device_to_host()`.

String reads dereference the character pointer, allocate a fixed buffer through callbacks, call `read_string()`, and return an error on truncation detection. Bitfield checks read the enclosing integer and apply a generated bitmask.

## Dependencies

This file depends on `TargetValue.h`, `Debug.h`, OMPD callback definitions, generated target metadata symbols from the OpenMP runtime, and the `ompd_device_type_sizes_t` table initialized by `omp-debug.cpp`. It relies on debugger callbacks for allocation, symbol lookup, memory reads, string reads, and target-to-host conversion.

## Integration Points

`omp-debug.cpp` uses `TValue` throughout to implement OMPD APIs without hard-coding host-side layout offsets. The GDB plugin provides the callbacks through `ompdModule.c`, and the runtime must expose OMPD metadata symbols for all accessed OpenMP runtime types and fields.

## Risks

The type cache uses `const char *` keys, so it relies on stable pointer identity for type-name strings rather than string contents. Chained operations rely on correct `pointerLevel` bookkeeping and assert on invalid use; with `NDEBUG` set in `omp-debug.cpp`, some misuse may not be caught in production. `access()` assigns the result of `getElementOffset()` and then overwrites the error code with `getElementSize()`, which can hide an offset failure before address arithmetic. `getString()` uses a fixed 512-byte buffer and does not implement the TODO for repeated reads.

## Test/Build Signals

Runtime signals include successful lookup of generated metadata symbols and absence of `dout` missing-symbol messages. OMPD APIs that traverse threads, tasks, teams, states, frames, ICVs, and display variables validate `TValue` indirectly. Build signals include successful C++11 compilation with callback and OMPD type declarations available.
