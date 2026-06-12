# Research: sources/valgrind/VEX/priv/host_generic_maddf.h

## Purpose

This header exposes the backend-only generic fused multiply-add helper interface. It declares functions for computing `x * y + z` as a ternary operation for 32-bit and 64-bit floating-point operands. The comments make the intended boundary clear: these helpers are for backend generated code and are not intended to be clean helper functions referenced directly from VEX IR.

## Important APIs/Data Structures

The header declares two public helper functions:

`h_generic_calc_MAddF32(Float* res, Float* argX, Float* argY, Float* argZ)` writes a single-precision result through `res`.

`h_generic_calc_MAddF64(Double* res, Double* argX, Double* argY, Double* argZ)` writes a double-precision result through `res`.

Both are annotated with `VEX_REGPARM(3)`, which is an ABI-level detail for calls emitted by VEX backends. The function signatures pass all operands by pointer, including the output, which matches generated-code helper-call conventions rather than a normal C arithmetic API.

## Control Flow

The header itself has no executable control flow. Its main structure is a conventional include guard, inclusion of `libvex_basictypes.h`, and the two external function declarations. Runtime behavior is provided by `host_generic_maddf.c`.

## Dependencies

The only direct include is `libvex_basictypes.h`, required for `Float`, `Double`, and `VEX_REGPARM`. The implementation file additionally depends on `main_util.h`, but this header keeps the declaration surface small.

## Integration Points

Instruction selectors and backend support code can include this header when they need to emit calls to the generic multiply-add helpers. The prototypes must match the implementation exactly because the helpers may be called from generated machine code with VEX's expected calling convention.

The header is paired with `host_generic_maddf.c`, which supplies the real software FMA behavior. It also indirectly fits with host instruction selection: when a target lacks an inline instruction for a relevant operation, the backend can choose these helpers.

## Risks

The primary risk is ABI mismatch. Removing or changing `VEX_REGPARM(3)`, changing pointer order, or changing scalar types would break generated-call sequences. Another risk is assuming these helpers are general IR-visible functions; the comments explicitly say they are backend entities.

Because all arguments are pointers, callers must pass valid, correctly aligned storage for the target ABI. Aliasing is not explicitly guarded here; unusual aliasing between `res` and input pointers would rely on the implementation's load/store order.

## Test/Build Signals

Build coverage should confirm every backend that includes this header still matches the implementation symbol names and calling convention. Functional tests belong with `host_generic_maddf.c`: generated helper calls should produce correct `Float` and `Double` results and preserve ABI expectations.
