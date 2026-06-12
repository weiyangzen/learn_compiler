# Research: sources/rust/tests/codegen-llvm/riscv-target-abi.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `riscv target abi`. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: None declared in this file beyond compiler-generated test entry points.

## Control Flow
- The source is primarily declarative: definitions are compiled and FileCheck verifies the resulting symbol, attribute, metadata, or instruction pattern.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions:riscv64gc riscv32gc riscv32imac`
- `//@[riscv64gc] compile-flags: --target=riscv64gc-unknown-linux-gnu`
- `//@[riscv64gc] needs-llvm-components: riscv`
- `//@[riscv32gc] compile-flags: --target=riscv32gc-unknown-linux-musl`
- `//@[riscv32gc] needs-llvm-components: riscv`
- `//@[riscv32imac] compile-flags: --target=riscv32imac-unknown-none-elf`
- `//@[riscv32imac] needs-llvm-components: riscv`
- Crate attributes:
- `#![feature(no_core, lang_items)]`
- `#![crate_type = "lib"]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 21 line(s).
- Test directives: 8 `//@` directive line(s).
- Compile flags observed:
- `//@[riscv64gc] compile-flags: --target=riscv64gc-unknown-linux-gnu`
- `//@[riscv32gc] compile-flags: --target=riscv32gc-unknown-linux-musl`
- `//@[riscv32imac] compile-flags: --target=riscv32imac-unknown-none-elf`
- Revision/target gating observed:
- `//@ revisions:riscv64gc riscv32gc riscv32imac`
- `//@[riscv64gc] compile-flags: --target=riscv64gc-unknown-linux-gnu`
- `//@[riscv64gc] needs-llvm-components: riscv`
- `//@[riscv32gc] compile-flags: --target=riscv32gc-unknown-linux-musl`
- `//@[riscv32gc] needs-llvm-components: riscv`
- `//@[riscv32imac] compile-flags: --target=riscv32imac-unknown-none-elf`
- `//@[riscv32imac] needs-llvm-components: riscv`
- Availability gates observed:
- `//@[riscv64gc] needs-llvm-components: riscv`
- `//@[riscv32gc] needs-llvm-components: riscv`
- `//@[riscv32imac] needs-llvm-components: riscv`
- FileCheck/assertion comments: 3 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
