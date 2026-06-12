# Research: sources/rust/tests/codegen-llvm/sanitizer/kcfi/naked-function.rs

## Purpose
This source is a focused `codegen-llvm` test for `#[unsafe(naked)]` function lowering and inline assembly emission. The leading/source comments frame the expected behavior as: the real function is defined the shim calls the real function Trick the compiler into generating an indirect call. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Thing`, `MyTrait`, `my_naked_function`, `main`.
- Data/type definitions: `Thing`, `MyTrait`.
- Codegen-relevant item attributes observed:
- `#[unsafe(naked)]`
- `#[unsafe(no_mangle)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses inline assembly, making the test sensitive to backend assembly syntax and target feature availability.
- uses `naked_asm!`, so prologue/epilogue suppression and section/alignment emission are central.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- Export surface: 1 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `my_naked_function`, `main`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- For naked functions, control transfers directly through the listed assembly instructions rather than compiler-generated prologue/epilogue code.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: aarch64 aarch64v8r x86_64`
- `//@ [aarch64] compile-flags: --target aarch64-unknown-none`
- `//@ [aarch64] needs-llvm-components: aarch64`
- `//@ [aarch64v8r] compile-flags: --target aarch64v8r-unknown-none`
- `//@ [aarch64v8r] needs-llvm-components: aarch64`
- `//@ [x86_64] compile-flags: --target x86_64-unknown-none`
- `//@ [x86_64] needs-llvm-components: x86`
- `//@ compile-flags: -Ctarget-feature=-crt-static -Zsanitizer=kcfi -Cno-prepopulate-passes -Copt-level=0`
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
- FileCheck surface includes 12 check/comment assertion line(s), covering: `symbol labels`, `signature continuations`, `KCFI metadata or bundles`, `call instruction shape`, `assembly symbol visibility`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.
- Naked-function tests are sensitive to assembly syntax, symbol decoration, section splitting, and exact alignment directives.

## Test/Build Signals
- Source size: 50 line(s).
- Test directives: 9 `//@` directive line(s).
- Compile flags observed:
- `//@ [aarch64] compile-flags: --target aarch64-unknown-none`
- `//@ [aarch64v8r] compile-flags: --target aarch64v8r-unknown-none`
- `//@ [x86_64] compile-flags: --target x86_64-unknown-none`
- `//@ compile-flags: -Ctarget-feature=-crt-static -Zsanitizer=kcfi -Cno-prepopulate-passes -Copt-level=0`
- Revision/target gating observed:
- `//@ revisions: aarch64 aarch64v8r x86_64`
- Availability gates observed:
- `//@ [aarch64] needs-llvm-components: aarch64`
- `//@ [aarch64v8r] needs-llvm-components: aarch64`
- `//@ [x86_64] needs-llvm-components: x86`
- FileCheck/assertion comments: 12 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
