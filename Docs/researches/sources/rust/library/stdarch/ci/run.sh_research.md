# Research: sources/rust/library/stdarch/ci/run.sh

## Purpose
This is the main per-target stdarch build/test driver used by CI for both native and Dockerized targets.

## Important APIs/Data Structures
- Required environment: `TARGET`.
- Environment switches: `PROFILE`, `NORUN`, `NOSTD`, `STDARCH_DISABLE_ASSERT_INSTR`, `STDARCH_TEST_EVERYTHING`, `STDARCH_TEST_SKIP_FEATURE`, and `STDARCH_TEST_SKIP_FUNCTION`.
- Core manifests: `crates/core_arch/Cargo.toml` and `examples/Cargo.toml`.
- Helper function: `cargo_test` switches between `cargo test` and `cargo build` based on `NORUN`.

## Control Flow
The script sets strict `RUSTFLAGS` with warnings denied, merge-functions disabled, and LLVM IR verification enabled. It applies target-specific flags for Windows ICF, 32-bit relocation model, x86_64 target-feature suppression, ARM NEON/FP16, AMDGCN target CPU, RISC-V crypto/bitmanip features, and other architectures. It then tests/builds `core_arch`, tests examples unless `NOSTD`, and runs additional feature-enabled passes for x86, MIPS64, s390x, and PowerPC. Finally, when runnable and not no-std, it runs example tests and the `hex` example.

## Dependencies
The script depends on POSIX `sh`, cargo, target toolchains/runners, the `core_arch` and examples manifests, and optional wasm runner configuration through wasmtime.

## Integration Points
It is called directly by the workflow for native Windows/macOS/thumb targets and indirectly via `ci/run-docker.sh` for Linux targets. It also coordinates with the assert-instruction macro by setting or honoring `STDARCH_DISABLE_ASSERT_INSTR`.

## Risks
Target-specific flags can affect generated instructions and test expectations. `NORUN` changes tests to builds, reducing runtime signal for unsupported targets. The `cargo_test` function constructs a shell command string and executes it unquoted, so arguments must remain controlled and simple.

## Test/Build Signals
Passing this script is the main signal that `core_arch` and examples compile or run for a target/profile under strict warning and LLVM verification flags. Additional target-feature passes provide broader codegen coverage for selected architectures.
