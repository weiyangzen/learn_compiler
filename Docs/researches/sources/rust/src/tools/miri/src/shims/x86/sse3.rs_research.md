# Research: sources/rust/src/tools/miri/src/shims/x86/sse3.rs

## Purpose
Implements the narrow SSE3 intrinsic surface currently needed by Miri, specifically `ldu.dq` for `_mm_lddqu_si128`. The intrinsic is modeled as an unaligned 128-bit memory copy because Miri does not model cache-line performance behavior.

## Important APIs/Data Structures
`EvalContextExt::emulate_x86_sse3_intrinsic`, `expect_target_feature_for_intrinsic`, `check_shim_sig_lenient`, `read_pointer`, `force_mplace`, and `mem_copy`.

## Control Flow
The dispatcher checks `sse3`, strips `llvm.x86.sse3.`, and matches `ldu.dq`. The arm validates one pointer argument, reads the pointer, forces the destination into memory, and copies the destination layout size non-overlapping from source to destination. Other names are reported as unsupported.

## Dependencies
Depends on Miri interpreter memory APIs, compiler ABI/type metadata, and the x86 intrinsic dispatch convention used by adjacent shim modules.

## Integration Points
Used when Rust `core::arch` lowers `_mm_lddqu_si128` to `llvm.x86.sse3.ldu.dq`. It relies on the interpreter memory subsystem to enforce pointer validity and alignment rules appropriate for an explicitly unaligned load.

## Risks
The main risk is treating the operation as too strict or too loose around memory validity. It should not add an artificial alignment requirement, but it must still preserve Miri checks for readable memory and destination writeability.

## Test/Build Signals
Compilation of Miri verifies the shim signature. Execution signals come from SSE3 intrinsic tests that load unaligned `__m128i` data and expect normal Miri memory diagnostics on invalid pointers.
