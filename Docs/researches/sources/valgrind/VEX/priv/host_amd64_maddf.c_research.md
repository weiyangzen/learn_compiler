# Research: sources/valgrind/VEX/priv/host_amd64_maddf.c

## Purpose

`host_amd64_maddf.c` defines AMD64-specific helper implementations for fused multiply-add style scalar operations. The helpers compute `x * y + z` for `Float` and `Double` inputs using AMD64 FMA4 inline assembly when the file is compiled for an AMD64 VEX build.

These helpers are backend-only entities. They are not IR-visible operations by themselves; they exist so the AMD64 instruction selector can call them as a fallback path for `Iop_MAddF32` and `Iop_MAddF64` when FMA4 is available but the operation is not emitted directly as FMA3.

## Important APIs and Data Structures

The file defines two functions under `#if defined(VGA_amd64)`:

- `h_amd64_calc_MAddF32_fma4(Float* res, Float* argX, Float* argY, Float* argZ)`
- `h_amd64_calc_MAddF64_fma4(Double* res, Double* argX, Double* argY, Double* argZ)`

Both functions are declared with `VEX_REGPARM(3)`, return `void`, and communicate the result through the first pointer argument. The input operands are pointer arguments, not scalar register arguments, which matches the selector's call setup: it allocates stack space, stores the three XMM operands into memory, passes pointers to result and input slots, calls the helper, then reloads the result from memory.

The only data types used directly are `Float` and `Double` from `libvex_basictypes.h`.

## Control Flow

Each helper is a single straight-line function. It executes one inline assembly statement and returns.

For `Float`, the assembly is `vfmaddss`, using XMM constraints for the output and three scalar single-precision inputs. For `Double`, the assembly is `vfmaddsd`, using the analogous scalar double-precision FMA4 instruction. The result is written to `*res`.

The entire implementation is conditional on `VGA_amd64`. If that macro is not defined, this C file contributes no helper definitions.

## Dependencies

The file includes:

- `libvex_basictypes.h` for `Float`, `Double`, and `VEX_REGPARM`.
- `host_amd64_maddf.h` for the matching helper declarations.

It also depends on a compiler/assembler path that accepts the inline assembly mnemonics `vfmaddss` and `vfmaddsd` with the operand constraints used here. Runtime use depends on the selector only calling these helpers when `VEX_HWCAPS_AMD64_FMA4` is present.

## Integration Points

The direct integration point is `host_amd64_isel.c`. In the scalar multiply-add lowering paths, the selector checks host capabilities. If FMA3 is present, it emits AVX FMA instructions directly. If FMA3 is not used and `VGA_amd64` plus the runtime `VEX_HWCAPS_AMD64_FMA4` bit indicate FMA4 support, it emits an `AMD64Instr_Call` to these helpers. Otherwise it calls the generic helpers from `host_generic_maddf.h`.

The helper ABI is memory based: result pointer first, then `x`, `y`, and `z` pointers. This mirrors the stack layout created by the selector for the `F32` and `F64` paths.

## Risks

The highest risk is ABI mismatch with the instruction selector. The helpers expect four valid pointers, and the selector relies on the first pointed-to slot receiving the result. Any change to argument order, pointer type, or result convention would break generated code.

The inline assembly is host- and assembler-specific. It is only compiled under `VGA_amd64`, but it still requires toolchain support for FMA4 mnemonics. Runtime execution must be guarded by accurate FMA4 capability detection.

Floating-point semantics can be subtle. These helpers use hardware FMA4 scalar instructions, so rounding, exception behavior, NaN propagation, and signed-zero behavior follow the host instruction. That is intentionally different from a separate multiply followed by add, and must match the intended VEX `Iop_MAddF32` and `Iop_MAddF64` semantics for the selected path.

## Test and Build Signals

No build or tests were run for this report. Source-level signals are minimal: the file is tiny, conditionally compiled under `VGA_amd64`, and exposes only the two helper definitions.

Useful verification after changes would include an AMD64 build with this file enabled, an assembler check for `vfmaddss` and `vfmaddsd`, and runtime tests for `Iop_MAddF32` and `Iop_MAddF64` on hosts or emulated capability configurations that exercise FMA3 direct lowering, FMA4 helper lowering, and generic-helper fallback.
