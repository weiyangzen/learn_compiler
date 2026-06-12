# Research: sources/rust/tests/ui/abi/compatibility.rs

## Purpose
This ABI UI test focuses on `compatibility`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[i686] compile-flags: --target i686-unknown-linux-gnu" "[i686] needs-llvm-components: x86" Compiletest directives include `check-pass`, `revisions: host`, `revisions: i686`, `revisions: x86-64`, `revisions: x86-64-win`, `revisions: arm`, `revisions: thumb`.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- trait `pub trait Any: 'static`
- trait `pub trait Clone: Sized`
- function `fn clone(&self) -> Self`
- struct `pub struct Vec<T>`
- struct `pub struct Global`
- struct `pub struct Box<T: ?Sized, A = Global>`
- struct `struct RcInner<T: ?Sized>`
- struct `pub struct Rc<T: ?Sized, A = Global>`
- struct `struct AtomicUsize`
- struct `struct ArcInner<T: ?Sized>`
- struct `pub struct Arc<T: ?Sized, A = Global>`
- ABI strings exercised: `C`
- Feature gates used: `no_core`, `rustc_attrs`, `lang_items`, `unsized_fn_params`, `transparent_unions`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.

## Dependencies
- compiletest directive `revisions: host`
- compiletest directive `revisions: i686`
- compiletest directive `revisions: x86-64`
- compiletest directive `revisions: x86-64-win`
- compiletest directive `revisions: arm`
- compiletest directive `revisions: thumb`
- compiletest directive `revisions: aarch64`
- compiletest directive `revisions: s390x`
- compiletest directive `revisions: mips`
- declares `extern crate minicore`
- imports `use minicore::*`
- imports `use prelude::*`
- imports `use super::*`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.

## Test/Build Signals
- Primary test signals: `check-pass`; `revisions: host`; `revisions: i686`; `revisions: x86-64`; `revisions: x86-64-win`; `revisions: arm`; `revisions: thumb`; `revisions: aarch64`; `revisions: s390x`; `revisions: mips`; `revisions: mips64`; `revisions: sparc`
- Successful type checking/analysis is the key signal; the test need not produce an executable.
- The source has 323 line(s), keeping the regression surface compact and reviewable.
