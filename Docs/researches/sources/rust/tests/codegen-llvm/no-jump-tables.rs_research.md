# Research: sources/rust/tests/codegen-llvm/no-jump-tables.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `no jump tables`. The leading/source comments frame the expected behavior as: Test that the `no-jump-tables` function attribute are (not) emitted when the `-Cjump-tables=no` flag is (not) set. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `foo`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `foo`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: unset set_no set_yes`
- `//@ needs-llvm-components: x86`
- `//@ compile-flags: --target x86_64-unknown-linux-gnu`
- `//@ [set_no] compile-flags: -Cjump-tables=no`
- `//@ [set_yes] compile-flags: -Cjump-tables=yes`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(no_core, lang_items)]`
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
- Source size: 25 line(s).
- Test directives: 6 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target x86_64-unknown-linux-gnu`
- `//@ [set_no] compile-flags: -Cjump-tables=no`
- `//@ [set_yes] compile-flags: -Cjump-tables=yes`
- Revision/target gating observed:
- `//@ revisions: unset set_no set_yes`
- Availability gates observed:
- `//@ needs-llvm-components: x86`
- FileCheck/assertion comments: 4 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
