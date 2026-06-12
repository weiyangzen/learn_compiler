# Research: sources/rustc_codegen_gcc/example/std_example.rs

## Purpose
This standard-library example exercises a wide set of std, intrinsic, numeric, coroutine, SIMD, process, thread, and ABI behaviors through the GCC codegen backend.

## Important APIs/Data Structures
The file uses `std::sync`, `std::thread`, `std::io`, `std::process`, float methods, 128-bit integer operations, `std::intrinsics::caller_location`, coroutines, x86 SIMD intrinsics under `feature="master"`, `LoopState`, `Instruction`, and `map` for by-value pair ABI checks.

## Control Flow
`main` locks a mutex, allocates a vector, writes stderr, spawns a thread, launches `true`, tests `Once`, enum equality, boxed enum pair passing, many float operations, saturating integer arithmetic, u128/i128 shifts/casts/multiplication, caller location, optional SIMD tests, coroutine resume, and prints `End`. SIMD helper functions validate SSE/AVX intrinsics via transmuted vectors and masks.

## Dependencies
It depends on std, nightly features `core_intrinsics`, `coroutines`, `coroutine_trait`, and `stmt_expr_attributes`, libc `printf`, and x86 target features when SIMD sections are enabled.

## Integration Points
`std_tests` compiles and runs this binary, passing `--target <triple>` as a runtime argument. With GCC master branch support it adds `--cfg feature="master"` to enable SIMD-specific coverage.

## Risks
Some tests depend on host tools (`true`), thread support, libm behavior, and target CPU features. SIMD code is cfg-gated but still sensitive to target feature handling. Thread output can interleave with other output, though the test does not compare exact stdout.

## Test/Build Signals
Successful execution reaches `End`. Assertion failures indicate backend issues around numeric operations, ABI passing, SIMD lowering, caller location, coroutine lowering, process/thread support, or std integration.
