# Research: sources/valgrind/VEX/priv/host_amd64_maddf.h

## Purpose

`host_amd64_maddf.h` declares AMD64-specific backend helper functions for scalar multiply-add operations. The helpers compute `x * y + z` as ternary floating-point operations and are intended for backend use only, not direct reference from VEX IR.

The header provides the contract consumed by `host_amd64_isel.c` when it wants an AMD64 FMA4 helper for `Iop_MAddF32` or `Iop_MAddF64`.

## Important APIs and Data Structures

The header declares, under `#if defined(VGA_amd64)`:

- `h_amd64_calc_MAddF32_fma4(Float*, Float*, Float*, Float*)`
- `h_amd64_calc_MAddF64_fma4(Double*, Double*, Double*, Double*)`

Both declarations use `extern VEX_REGPARM(3)` and return `void`. The first pointer is the output slot, and the remaining three pointers identify the input operands.

The header relies on `Float` and `Double` from `libvex_basictypes.h`. It has an include guard, `__VEX_HOST_AMD64_MADDF_H`, to avoid repeated declaration.

## Control Flow

This header has no runtime control flow. Its compile-time flow is:

1. Apply the include guard.
2. Include `libvex_basictypes.h`.
3. If `VGA_amd64` is defined, declare the two FMA4 helper functions.
4. Close the conditional and include guard.

## Dependencies

The only included dependency is `libvex_basictypes.h`, which supplies VEX's basic floating-point types and `VEX_REGPARM`.

The declarations correspond to implementations in `host_amd64_maddf.c`. They are included by the AMD64 instruction selector so helper addresses can be referenced in generated call instructions.

## Integration Points

`host_amd64_isel.c` includes this header and conditionally references `h_amd64_calc_MAddF32_fma4` and `h_amd64_calc_MAddF64_fma4` in its multiply-add lowering. The selector's generated call shape must match the pointer-based function signatures declared here.

The header also sits beside `host_generic_maddf.h` in the selector's dependency set: AMD64 FMA4 helpers are preferred when the FMA4 capability bit is available, while generic helpers provide the fallback.

## Risks

Because these declarations describe generated-code call targets, signature drift is risky. Changing `VEX_REGPARM`, return type, argument count, argument order, or pointer types without changing the selector and implementation would corrupt helper calls.

The `VGA_amd64` guard must remain aligned with the implementation guard in `host_amd64_maddf.c`. If the declaration and definition conditionals diverge, AMD64 builds could see missing symbols or non-AMD64 builds could expose unusable declarations.

The header documents that these helpers cannot be seen or referenced from IR. Treating them as frontend IR helpers would bypass the backend-specific capability and calling-convention assumptions.

## Test and Build Signals

No build or tests were run for this report. The main source-level signal is the simple include guard plus matching `VGA_amd64` conditional declarations.

Useful verification after changes would include compiling the AMD64 backend, checking that `host_amd64_isel.c` still sees these declarations when `VGA_amd64` is defined, and confirming that non-AMD64 builds do not require these symbols.
