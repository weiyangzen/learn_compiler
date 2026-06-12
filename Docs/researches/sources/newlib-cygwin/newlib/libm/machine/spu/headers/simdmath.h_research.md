# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/simdmath.h

## Purpose
This header is the central public declaration catalog for the SPU/AltiVec SIMD math library. It does not implement algorithms; it establishes constants, shared result structures, platform fences, and prototypes consumed by the individual machine headers. The file is 268 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
`simdmath.h` is the public SIMD math declaration surface. It defines mathematical constants, shared integer-division result structs, SPU-specific long-long result structs, and prototypes for float4 and double2 math entry points. Important APIs/data structures include `divi4_t`, `divu4_t`, `llroundf4_t`, `lldivi2_t`, `lldivu2_t`, and the large prototype set from `acosf4` through `truncd2`. The local scan found 14 preprocessor definitions.

Detected callable surface:
- `vector signed int absi4(vector signed int x);`
- `vector float acosf4(vector float x);`
- `vector float acoshf4(vector float x);`
- `vector float asinf4(vector float x);`
- `vector float asinhf4(vector float x);`
- `vector float atanf4(vector float x);`
- `vector float atanhf4(vector float x);`
- `vector float atan2f4(vector float y, vector float x);`
- `vector float cbrtf4(vector float x);`
- `vector float ceilf4(vector float x);`
- `vector float copysignf4(vector float x, vector float y);`
- `vector float cosf4(vector float x);`

## Control Flow
Control flow is compile-time only: C++ linkage guards wrap the declarations, platform checks reject non-SPU/non-AltiVec targets, common typedefs/prototypes are declared first, and SPU-only double/long-long APIs are declared inside `#ifdef __SPU__`.

## Dependencies
no direct includes; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the public SIMD math include surface: C and C++ callers include it for prototypes, while individual implementation headers match these declared names without leading underscores at the installed API layer.

## Risks
Risk is declaration drift: prototypes, typedefs, or constants in this catalog must stay aligned with implementation headers and platform-specific build fences. A mismatch can compile callers against functions that are absent or have incompatible vector return layouts.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Additional signal is that both C and C++ translation units can include it and that non-SPU/non-AltiVec targets intentionally hit `#error Bad platform`.
