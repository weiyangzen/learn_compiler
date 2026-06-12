# Research: sources/rust/tests/codegen-llvm/sanitizer/sanitize-off-asan-kasan.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that the `#[sanitize(address = "off")]` attribute also turns off the kernel address sanitizer. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `unsanitized`, `sanitized`.
- Export surface: 2 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `unsanitized`, `sanitized`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Zsanitizer=kernel-address -Ctarget-feature=-crt-static -Copt-level=0`
- `//@ revisions: aarch64 aarch64v8r riscv64imac riscv64gc x86_64`
- `//@[aarch64] compile-flags: --target aarch64-unknown-none`
- `//@[aarch64] needs-llvm-components: aarch64`
- `//@[aarch64v8r] compile-flags: --target aarch64v8r-unknown-none`
- `//@[aarch64v8r] needs-llvm-components: aarch64`
- `//@[riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf`
- `//@[riscv64imac] needs-llvm-components: riscv`
- `//@[riscv64gc] compile-flags: --target riscv64gc-unknown-none-elf`
- `//@[riscv64gc] needs-llvm-components: riscv`
- `//@[x86_64] compile-flags: --target x86_64-unknown-none`
- `//@[x86_64] needs-llvm-components: x86`
- Crate attributes:
- `#![crate_type = "rlib"]`
- `#![feature(no_core, sanitize, lang_items)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 12 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `sanitizer attributes`, `call instruction shape`, `load lowering`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 44 line(s).
- Test directives: 13 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zsanitizer=kernel-address -Ctarget-feature=-crt-static -Copt-level=0`
- `//@[aarch64] compile-flags: --target aarch64-unknown-none`
- `//@[aarch64v8r] compile-flags: --target aarch64v8r-unknown-none`
- `//@[riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf`
- `//@[riscv64gc] compile-flags: --target riscv64gc-unknown-none-elf`
- `//@[x86_64] compile-flags: --target x86_64-unknown-none`
- Revision/target gating observed:
- `//@ revisions: aarch64 aarch64v8r riscv64imac riscv64gc x86_64`
- `//@[aarch64] compile-flags: --target aarch64-unknown-none`
- `//@[aarch64] needs-llvm-components: aarch64`
- `//@[aarch64v8r] compile-flags: --target aarch64v8r-unknown-none`
- `//@[aarch64v8r] needs-llvm-components: aarch64`
- `//@[riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf`
- `//@[riscv64imac] needs-llvm-components: riscv`
- `//@[riscv64gc] compile-flags: --target riscv64gc-unknown-none-elf`
- `//@[riscv64gc] needs-llvm-components: riscv`
- `//@[x86_64] compile-flags: --target x86_64-unknown-none`
- ... 1 more in the source file.
- Availability gates observed:
- `//@[aarch64] needs-llvm-components: aarch64`
- `//@[aarch64v8r] needs-llvm-components: aarch64`
- `//@[riscv64imac] needs-llvm-components: riscv`
- `//@[riscv64gc] needs-llvm-components: riscv`
- `//@[x86_64] needs-llvm-components: x86`
- FileCheck/assertion comments: 12 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
