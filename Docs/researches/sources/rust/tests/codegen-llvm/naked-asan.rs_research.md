# Research: sources/rust/tests/codegen-llvm/naked-asan.rs

## Purpose
This source is a focused `codegen-llvm` test for `#[unsafe(naked)]` function lowering and inline assembly emission. The leading/source comments frame the expected behavior as: Make sure we do not request sanitizers for naked functions. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `caller`, `page_fault_handler`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses inline assembly, making the test sensitive to backend assembly syntax and target feature availability.
- uses `naked_asm!`, so prologue/epilogue suppression and section/alignment emission are central.
- exports stable symbol names for FileCheck matching.
- Export surface: 2 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `caller`, `page_fault_handler`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- For naked functions, control transfers directly through the listed assembly instructions rather than compiler-generated prologue/epilogue code.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ needs-llvm-components: x86`
- `//@ compile-flags: --target x86_64-unknown-linux-gnu -Zsanitizer=address -Ctarget-feature=-crt-static`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`
- `#![no_std]`
- `#![no_core]`
- `#![feature(abi_x86_interrupt)]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 4 check/comment assertion line(s), covering: `negative assertions`, `sanitizer attributes`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.
- Naked-function tests are sensitive to assembly syntax, symbol decoration, section splitting, and exact alignment directives.

## Test/Build Signals
- Source size: 30 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target x86_64-unknown-linux-gnu -Zsanitizer=address -Ctarget-feature=-crt-static`
- Availability gates observed:
- `//@ needs-llvm-components: x86`
- FileCheck/assertion comments: 4 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
