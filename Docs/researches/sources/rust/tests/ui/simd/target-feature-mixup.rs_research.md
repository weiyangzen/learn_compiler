# Research: sources/rust/tests/ui/simd/target-feature-mixup.rs

## Purpose
`target-feature-mixup.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes mod `minisimd`, fn `main`, fn `is_sigill`, fn `is_sigill`, mod `test`, type `__m128i`. It is driven by //@ run-pass, //@ needs-subprocess, //@ ignore-fuchsia must translate zircon signal to SIGILL, FIXME (#58590), //@ ignore-backends: gcc, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `mod` `minisimd` declared as `mod minisimd;`
- line 19: `fn` `main` declared as `fn main() {`
- line 44: `fn` `is_sigill` declared as `fn is_sigill(status: ExitStatus) -> bool {`
- line 50: `fn` `is_sigill` declared as `fn is_sigill(status: ExitStatus) -> bool {`
- line 56: `mod` `test` declared as `mod test {`
- line 58: `type` `__m128i` declared as `type __m128i = super::u64x2;`
- line 61: `type` `__m256i` declared as `type __m256i = super::u64x4;`
- line 64: `type` `__m512i` declared as `type __m512i = super::u64x8;`
- line 66: `fn` `main` declared as `pub fn main(level: &str) {`
- line 81: `macro_rules` `mains` declared as `macro_rules! mains {`
- line 115: `fn` `main_normal` declared as `unsafe fn main_normal(level: &str) { ... }`
- line 117: `fn` `main_sse` declared as `unsafe fn main_sse(level: &str) { ... }`
- line 119: `fn` `main_avx` declared as `unsafe fn main_avx(level: &str) { ... }`
- line 121: `fn` `main_avx512` declared as `unsafe fn main_avx512(level: &str) { ... }`
- line 126: `fn` `id_sse_128` declared as `unsafe fn id_sse_128(a: __m128i) -> __m128i {`
- line 132: `fn` `id_sse_256` declared as `unsafe fn id_sse_256(a: __m256i) -> __m256i {`
- line 138: `fn` `id_sse_512` declared as `unsafe fn id_sse_512(a: __m512i) -> __m512i {`
- line 144: `fn` `id_avx_128` declared as `unsafe fn id_avx_128(a: __m128i) -> __m128i {`
- ... 7 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 5: `//@ needs-subprocess`
- line 6: `//@ ignore-fuchsia must translate zircon signal to SIGILL, FIXME (#58590)`
- line 7: `//@ ignore-backends: gcc`
- line 2: `#![allow(unused_variables)]`
- line 3: `#![allow(overflowing_literals)]`
- line 9: `#![feature(repr_simd)]`
- line 11: `#[path = "../../auxiliary/minisimd.rs"]`
- line 13: `#[allow(unused)]`
- line 43: `#[cfg(unix)]`
- line 49: `#[cfg(windows)]`
- line 54: `#[cfg(any(target_arch = "x86", target_arch = "x86_64"))]`
- line 55: `#[allow(nonstandard_style)]`
- line 116: `#[target_feature(enable = "sse2")]`
- line 118: `#[target_feature(enable = "avx")]`
- line 120: `#[target_feature(enable = "avx512bw")]`
- ... 10 additional entries omitted from this compact per-file report

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 20: `if let Some(level) = env::args().nth(1) {`
- line 24: `let me = env::current_exe().unwrap();`
- line 25: `for level in ["sse", "avx", "avx512"].iter() {`
- line 26: `let status = Command::new(&me).arg(level).status().unwrap();`
- line 27: `if status.success() {`
- line 39: `panic!("invalid status at {}: {}", level, status);`
- line 46: `status.signal() == Some(4)`
- line 51: `status.code() == Some(0xc000001d)`
- line 93: `assert_eq!(id_sse_128(m128), m128);`
- line 94: `assert_eq!(id_sse_256(m256), m256);`
- line 95: `assert_eq!(id_sse_512(m512), m512);`
- line 100: `assert_eq!(id_avx_128(m128), m128);`
- line 101: `assert_eq!(id_avx_256(m256), m256);`
- line 102: `assert_eq!(id_avx_512(m512), m512);`
- ... 21 additional entries omitted from this compact per-file report

## Dependencies
- line 14: `use minisimd::*`
- line 16: `use std::process::{Command, ExitStatus}`
- line 17: `use std::env`
- line 45: `use std::os::unix::prelude::*`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/target-feature-mixup.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `target_feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 183 line(s); detected named item count: 25.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ needs-subprocess; //@ ignore-fuchsia must translate zircon signal to SIGILL, FIXME (#58590); //@ ignore-backends: gcc
- Attributes/features: #![allow(unused_variables)]; #![allow(overflowing_literals)]; #![feature(repr_simd)]; #[path = "../../auxiliary/minisimd.rs"]; #[allow(unused)]; #[cfg(unix)]; #[cfg(windows)]; #[cfg(any(target_arch = "x86", target_arch = "x86_64"))]; #[allow(nonstandard_style)]; #[target_feature(enable = "sse2")]
- Source comments that document intent: line 32: `// We don't actually know if our computer has the requisite target features` | line 33: `// for the test below. Testing for that will get added to libstd later so` | line 34: `// for now just assume sigill means this is a machine that can't run this test.` | line 57: `// An SSE type`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
