# Research: sources/rust/tests/codegen-llvm/preserve-none.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `preserve none`. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `peach`, `quince`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[inline(never)]`
- Behavioral features exercised:
- contains diverging `loop {}` bodies to force signature emission without relying on normal returns.
- exports stable symbol names for FileCheck matching.
- Export surface: 2 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `peach`, `quince`.
- Several bodies intentionally diverge with `loop {}` so the test can assert ABI/signature lowering independently of a concrete implementation return path.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: X86 AARCH64 UNSUPPORTED`
- `//@ [X86] compile-flags: -C no-prepopulate-passes --target=x86_64-unknown-linux-gnu`
- `//@ [X86] needs-llvm-components: x86`
- `//@ [AARCH64] compile-flags: -C no-prepopulate-passes --target=aarch64-unknown-linux-gnu`
- `//@ [AARCH64] needs-llvm-components: aarch64`
- `//@ [UNSUPPORTED] compile-flags: -C no-prepopulate-passes --target=i686-unknown-linux-gnu`
- `//@ [UNSUPPORTED] needs-llvm-components: x86`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(rust_preserve_none_cc)]`
- `#![feature(no_core, lang_items)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 6 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 33 line(s).
- Test directives: 8 `//@` directive line(s).
- Compile flags observed:
- `//@ [X86] compile-flags: -C no-prepopulate-passes --target=x86_64-unknown-linux-gnu`
- `//@ [AARCH64] compile-flags: -C no-prepopulate-passes --target=aarch64-unknown-linux-gnu`
- `//@ [UNSUPPORTED] compile-flags: -C no-prepopulate-passes --target=i686-unknown-linux-gnu`
- Revision/target gating observed:
- `//@ revisions: X86 AARCH64 UNSUPPORTED`
- Availability gates observed:
- `//@ [X86] needs-llvm-components: x86`
- `//@ [AARCH64] needs-llvm-components: aarch64`
- `//@ [UNSUPPORTED] needs-llvm-components: x86`
- FileCheck/assertion comments: 6 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
