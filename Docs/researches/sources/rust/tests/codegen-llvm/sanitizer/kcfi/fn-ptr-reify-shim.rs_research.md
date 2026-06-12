# Research: sources/rust/tests/codegen-llvm/sanitizer/kcfi/fn-ptr-reify-shim.rs

## Purpose
This source is a focused `codegen-llvm` test for KCFI operand bundles, type identifiers, and sanitizer flags. The leading/source comments frame the expected behavior as: A `ReifyShim` should only be created when the trait is dyn-compatible. Not dyn-compatible because the `Self: Sized` bound is missing. `DynCompatible` is indeed dyn-compatible. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `DynCompatible`, `dyn_name`, `dyn_name_default`, `NotDynCompatible`, `not_dyn_name`, `not_dyn_name_default`, `S`, `main`.
- Data/type definitions: `DynCompatible`, `NotDynCompatible`, `S`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 7 function(s): `dyn_name`, `dyn_name_default`, `not_dyn_name`, `not_dyn_name_default`, `main`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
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
- FileCheck surface includes 4 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 76 line(s).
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
- FileCheck/assertion comments: 4 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
