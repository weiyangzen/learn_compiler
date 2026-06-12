# Research: sources/rust/tests/codegen-llvm/some-abis-do-extend-params-to-32-bits.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises platform ABI lowering coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `c_arg_u8`, `c_arg_u16`, `c_arg_u32`, `c_arg_u64`, `c_arg_i8`.

## Important APIs/Data Structures
- Named functions: `c_arg_u8`, `c_arg_u16`, `c_arg_u32`, `c_arg_u64`, `c_arg_i8`, `c_arg_i16`, `c_arg_i32`, `c_arg_i64`, `c_ret_u8`, `c_ret_u16`, `c_ret_u32`, `c_ret_u64`, plus 4 more.
- Exported `#[no_mangle]` entry points: `c_arg_u8`, `c_arg_u16`, `c_arg_u32`, `c_arg_u64`, `c_arg_i8`, `c_arg_i16`, `c_arg_i32`, `c_arg_i64`, `c_ret_u8`, `c_ret_u16`, `c_ret_u32`, `c_ret_u64`, plus 4 more.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `c_arg_u8`, `c_arg_u16`, `c_arg_u32`, `c_arg_u64`, `c_arg_i8`, `c_arg_i16`, plus 10 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; AArch64 target support; Windows/MSVC target-specific LLVM lowering.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `add-minicore`; `compile-flags: -Cno-prepopulate-passes -Copt-level=0`; `revisions:x86_64 i686 aarch64-apple aarch64-windows aarch64-linux arm riscv`; `[x86_64] compile-flags: --target x86_64-unknown-uefi`; `[x86_64] needs-llvm-components: x86`; `[i686] compile-flags: --target i686-unknown-linux-musl`; `[i686] needs-llvm-components: x86`; `[aarch64-windows] compile-flags: --target aarch64-pc-windows-msvc`; plus 9 more. Nightly features enabled: `no_core`, `lang_items`. FileCheck signal: this file relies on compile success or absence-oriented directives more than dense CHECK lines. The crate is built as a library so exported symbols are available for IR matching.
