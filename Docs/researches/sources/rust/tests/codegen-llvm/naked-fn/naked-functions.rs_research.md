# Research: sources/rust/tests/codegen-llvm/naked-fn/naked-functions.rs

## Purpose
This source is a focused `codegen-llvm` test for `#[unsafe(naked)]` function lowering and inline assembly emission. The leading/source comments frame the expected behavior as: ignore-tidy-linelength  . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `naked_empty`, `naked_with_args_and_return`, `test_link_section`, `fastcall_cc`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[link_section = cfg_select!(`
- `#[cfg(target_os = "windows")]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses inline assembly, making the test sensitive to backend assembly syntax and target feature availability.
- uses `naked_asm!`, so prologue/epilogue suppression and section/alignment emission are central.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 4 `pub` occurrence(s) and 4 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 4 function(s): `naked_empty`, `naked_with_args_and_return`, `test_link_section`, `fastcall_cc`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- For naked functions, control transfers directly through the listed assembly instructions rather than compiler-generated prologue/epilogue code.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: linux linux_no_function_sections  macos thumb`
- `//@ revisions: win_x86_msvc win_x86_gnu win_i686_gnu win_x86_gnu_function_sections`
- `//@[linux] compile-flags: --target x86_64-unknown-linux-gnu`
- `//@[linux] needs-llvm-components: x86`
- `//@[linux_no_function_sections] compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-sections=false`
- `//@[linux_no_function_sections] needs-llvm-components: x86`
- `//@[win_x86_gnu] compile-flags: --target x86_64-pc-windows-gnu`
- `//@[win_x86_gnu] needs-llvm-components: x86`
- `//@[win_x86_gnu_function_sections] compile-flags: --target x86_64-pc-windows-gnu -Zfunction-sections`
- `//@[win_x86_gnu_function_sections] needs-llvm-components: x86`
- `//@[win_x86_msvc] compile-flags: --target x86_64-pc-windows-msvc`
- `//@[win_x86_msvc] needs-llvm-components: x86`
- `//@[win_i686_gnu] compile-flags: --target i686-pc-windows-gnu`
- ... 5 more in the source file.
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(no_core, lang_items, rustc_attrs, cfg_target_object_format)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 84 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `call instruction shape`, `return instruction shape`, `assembly section directives`, `assembly symbol visibility`, `assembly alignment`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Naked-function tests are sensitive to assembly syntax, symbol decoration, section splitting, and exact alignment directives.

## Test/Build Signals
- Source size: 209 line(s).
- Test directives: 19 `//@` directive line(s).
- Compile flags observed:
- `//@[linux] compile-flags: --target x86_64-unknown-linux-gnu`
- `//@[linux_no_function_sections] compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-sections=false`
- `//@[win_x86_gnu] compile-flags: --target x86_64-pc-windows-gnu`
- `//@[win_x86_gnu_function_sections] compile-flags: --target x86_64-pc-windows-gnu -Zfunction-sections`
- `//@[win_x86_msvc] compile-flags: --target x86_64-pc-windows-msvc`
- `//@[win_i686_gnu] compile-flags: --target i686-pc-windows-gnu`
- `//@[macos] compile-flags: --target aarch64-apple-darwin`
- `//@[thumb] compile-flags: --target thumbv7em-none-eabi`
- Revision/target gating observed:
- `//@ revisions: linux linux_no_function_sections  macos thumb`
- `//@ revisions: win_x86_msvc win_x86_gnu win_i686_gnu win_x86_gnu_function_sections`
- `//@[linux] compile-flags: --target x86_64-unknown-linux-gnu`
- `//@[linux] needs-llvm-components: x86`
- `//@[linux_no_function_sections] compile-flags: --target x86_64-unknown-linux-gnu -Zfunction-sections=false`
- `//@[linux_no_function_sections] needs-llvm-components: x86`
- `//@[win_x86_gnu] compile-flags: --target x86_64-pc-windows-gnu`
- `//@[win_x86_gnu] needs-llvm-components: x86`
- `//@[win_x86_gnu_function_sections] compile-flags: --target x86_64-pc-windows-gnu -Zfunction-sections`
- `//@[win_x86_gnu_function_sections] needs-llvm-components: x86`
- ... 8 more in the source file.
- Availability gates observed:
- `//@[linux] needs-llvm-components: x86`
- `//@[linux_no_function_sections] needs-llvm-components: x86`
- `//@[win_x86_gnu] needs-llvm-components: x86`
- `//@[win_x86_gnu_function_sections] needs-llvm-components: x86`
- `//@[win_x86_msvc] needs-llvm-components: x86`
- `//@[win_i686_gnu] needs-llvm-components: x86`
- `//@[macos] needs-llvm-components: aarch64`
- `//@[thumb] needs-llvm-components: arm`
- FileCheck/assertion comments: 84 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
