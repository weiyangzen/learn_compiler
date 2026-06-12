# Research: sources/musl/src/internal/libm.h

## Purpose

Defines musl's private libm support surface: floating-point representation helpers, precision barriers, bit extraction macros, argument-reduction kernels, trig kernels, lgamma helpers, and math error constructors shared by the math implementation.

## Important APIs/Data Structures

Functions and aliases: `enough`, `eval_as_double`, `fp_barrierf`, `fp_barrier`, `fp_barrierl`, `fp_force_evalf`, `fp_force_eval`, `fp_force_evall`.

Data structures: `union ldshape`.

Macros/constants: `_LIBM_H`, `WANT_ROUNDING`, `WANT_SNAN`, `issignalingf_inline(x)`, `issignaling_inline(x)`, `TOINT_INTRINSICS`, `predict_true(x)`, `predict_false(x)`, `predict_true(x)`, `predict_false(x)`, `fp_barrierf`, `fp_barrier`, `fp_barrierl`, `fp_force_evalf`, `fp_force_eval`, `fp_force_evall`, `FORCE_EVAL(x)`, `asuint(f)`, and 11 more.

## Control Flow

The file is organized around conditional compatibility paths, iteration over tables/lists, 6 return site(s).

## Dependencies

Direct includes: `<stdint.h>`, `<float.h>`, `<math.h>`, `<endian.h>`, `"fp_arch.h"`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `enough` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
