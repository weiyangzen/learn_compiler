# Research: sources/llvm-project/openmp/libompd/src/TargetValue.h

## Purpose

`TargetValue.h` declares the C++ abstraction that libompd uses to inspect data in the debug target. It defines cached target type metadata, composable target value navigation, typed base-value reads, and an error state model for chained operations.

## Important APIs/Data Structures

- `TTypeFactory` owns a map from `ompd_address_space_context_t *` to type-name maps and returns cached `TType` objects.
- `TType` stores `typeSize`, field offset/size maps, bitfield masks, descriptor segment, type name, context, and a void marker.
- `TError` stores an `ompd_rc_t` for chainable error propagation.
- `TValue` stores error state, type pointer, pointer level, address-space context, optional thread context, current target address, and field size.
- `TBaseValue` extends `TValue` with `baseTypeSize` and provides raw and templated `getValue()` helpers.
- Static global helpers include thread-local `tf`, `nullType`, and `TValue::callbacks`/`TValue::type_sizes` declarations.

## Control Flow

Callers construct a `TValue` from a symbol name or address, then chain casts, dereferences, field accesses, array-element access, bitfield checks, and base reads. The class design keeps an `ompd_rc_t` inside the value so later operations can short-circuit if an earlier operation failed. `TBaseValue::getValue<T>()` reads bytes using the dynamic base size and sign-extends through integer casts when the destination type is wider.

## Dependencies

The header depends on `omp-tools.h`, `ompd-private.h`, C++ `<cassert>`, `<map>`, and `<string>`. It is only active as a C++ API under `#ifdef __cplusplus`, while `EXTERN_C` is defined for mixed C/C++ declarations.

## Integration Points

`TargetValue.cpp` implements this interface, and `omp-debug.cpp` uses it to traverse LLVM OpenMP runtime internals such as `kmp_base_info_t`, `kmp_base_team_t`, `kmp_taskdata_t`, `ompt_task_info_t`, and generated OMPD layout symbols. The callback table is initialized from `ompd_initialize()`.

## Risks

The header defines `static thread_local TTypeFactory tf` and `static TType nullType` in the header, so each translation unit gets separate instances. The type cache key uses raw `const char *` rather than `std::string`, which is safe for string literals but risky for dynamically allocated names. Assertions protect several invalid navigation cases, but assertion behavior depends on compile flags. The templated base read assumes base sizes of 1, 2, 4, or 8 bytes.

## Test/Build Signals

Build signals include successful inclusion from C++ OMPD implementation files and correct resolution of OMPD callback/type definitions. Runtime signals are successful chained reads in OMPD APIs and correct behavior across target word sizes and pointer sizes after `initTypeSizes()` initializes `TValue::type_sizes`.
