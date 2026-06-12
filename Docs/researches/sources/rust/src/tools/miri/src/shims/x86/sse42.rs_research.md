# Research: sources/rust/src/tools/miri/src/shims/x86/sse42.rs

## Purpose
Implements SSE4.2 string comparison and CRC32 intrinsics for Miri. It models `pcmp*str*` immediate-byte semantics for explicit and implicit string lengths and computes CRC32C for `_mm_crc32_*` intrinsics.

## Important APIs/Data Structures
`compare_strings`, `deconstruct_args`, `implicit_len`, `default_len`, and `EvalContextExt::emulate_x86_sse42_intrinsic`. Important constants are `USE_WORDS` and `USE_SIGNED`; important external helper is `compute_crc32`.

## Control Flow
`deconstruct_args` decodes explicit versus implicit forms from the intrinsic name, reads lengths and immediates, clamps explicit lengths, and transmutes `__m128i` operands into byte or word arrays. `compare_strings` then implements equal-any, ranges, equality, and substring modes plus polarity handling. The public dispatcher converts the mask into mask vectors, indexes, flag bits, string-end predicates, or CRC values depending on the intrinsic name.

## Dependencies
Depends on `rustc_abi::Size`, MIR binary ops for element equality/range comparisons, target architecture metadata for the x86_64-only CRC64 form, Miri layout/transmute APIs, and the math shim CRC implementation.

## Integration Points
Feeds Miri emulation for Rust SSE4.2 `core::arch` APIs such as `_mm_cmpistr*`, `_mm_cmpestr*`, and `_mm_crc32_u*`. It is sensitive to LLVM symbol spelling and to the shared convention that the intrinsic prefix has already been verified.

## Risks
The string-comparison immediate byte is dense and easy to misinterpret, especially polarity, output selection, signed versus unsigned ranges, and implicit null-length handling. CRC64 is only supported on x86_64, and incorrect architecture gating would expose an intrinsic on unsupported targets.

## Test/Build Signals
Compilation catches signature and layout API drift. Runtime tests should exercise all four comparison modes, explicit/implicit length variants, mask versus index outputs, byte and word operands, signed ranges, polarity bits, and CRC sizes including the x86_64-specific 64-bit form.
