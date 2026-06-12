# Research: sources/valgrind/VEX/priv/guest_generic_x87.h

## Purpose

This header declares shared x87 and SSE4.2 helper APIs used by x86 and amd64 guest support. It also defines concrete structures and offsets for real x87 save-state layouts.

## Important APIs/Data Structures

- `convert_f64le_to_f80le` and `convert_f80le_to_f64le` expose little-endian 64-bit/80-bit floating-point conversion helpers.
- `Fpu_State` represents the full real x87 state with 14 16-bit environment words and 80 bytes of register storage.
- `Fpu_State_16` represents the 16-bit `FNSAVE` x87 state with 7 environment words and 80 register bytes.
- `FP_ENV_*`, `FP_REG(ii)`, and `FPS_ENV_*` macros define offsets into those x87 environment/register layouts.
- `x86amd64g_calculate_FXTRACT` is a clean helper for generated x86/amd64 `FXTRACT` code.
- `compute_PCMPxSTRx` and `compute_PCMPxSTRx_wide` declare helpers for 8-bit and 16-bit SSE4.2 string-comparison instructions.

## Control Flow

The header does not implement control flow, but it establishes call conventions. Conversion helpers read from input byte arrays and write output byte arrays. `FXTRACT` takes a double payload encoded as `ULong` and a selector flag. PCMP helpers receive output buffers, argument vectors, precomputed zero/length masks, the instruction immediate, and a flag choosing mask-form versus index-form output; they return `True` only for implemented immediate cases.

## Dependencies

The header depends only on `libvex_basictypes.h` for VEX scalar types and `V128`. It deliberately avoids depending on x86- or amd64-specific guest definitions, keeping the declarations usable by both front ends.

## Integration Points

x86 and amd64 helper files include this header to share x87 state layout knowledge and helper declarations. Instruction translators and runtime helper code use the exported functions to handle floating-point state conversions, `FXTRACT`, and SSE4.2 string operations without duplicating architecture-neutral logic.

## Risks

- The x87 state-layout macros are offset contracts; mistakes or later structure changes would break save/restore semantics.
- Conversion APIs explicitly assume little-endian byte arrays.
- The PCMP helper contract requires callers to prepare masks with the exact narrow or wide width described in the comments.
- Public comments document semantic limitations around NaN preservation and rounding; callers should not depend on payload-exact IEEE behaviour.

## Test/Build Signals

Compile x86 and amd64 guest support to validate shared declarations. Runtime tests should exercise x87 save-state layout usage, double/extended conversions, `FXTRACT`, and PCMP string helpers through both x86 and amd64 translated code paths.
