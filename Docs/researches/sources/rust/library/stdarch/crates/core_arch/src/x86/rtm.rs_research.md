# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/rtm.rs

## Purpose

This file implements wrappers for Intel Restricted Transactional Memory (RTM), part of TSX. It exposes transaction begin/end/abort/test operations and constants for decoding transaction abort status.

## Important APIs/Data Structures

The public constants are `_XBEGIN_STARTED`, `_XABORT_EXPLICIT`, `_XABORT_RETRY`, `_XABORT_CONFLICT`, `_XABORT_CAPACITY`, `_XABORT_DEBUG`, and `_XABORT_NESTED`. Public functions are unsafe `_xbegin() -> u32`, `_xend()`, `_xabort<const IMM8: u32>()`, `_xtest() -> u8`, and safe const `_xabort_code(status: u32) -> u32`.

The LLVM bindings are `x86_xbegin`, `x86_xend`, `x86_xabort`, and `x86_xtest`.

## Control Flow

`_xbegin` starts a transaction and returns either `_XBEGIN_STARTED` or an abort status. `_xend` closes an active transaction. `_xabort` validates its 8-bit immediate and requests an explicit abort. `_xtest` returns whether execution is currently transactional. `_xabort_code` extracts bits 24 through 31 from an abort status.

## Dependencies

The file depends on LLVM RTM intrinsics, `static_assert_uimm_bits!` for `_xabort`'s immediate validation, and test-only `stdarch_test::assert_instr`/`simd_test`.

## Integration Points

`x86/mod.rs` reexports this module behind the unstable `stdarch_x86_rtm` feature. The instruction wrappers require `#[target_feature(enable = "rtm")]`. Code using these APIs must handle both successful starts and abort status returns from `_xbegin`.

## Risks

RTM availability is CPU- and microcode-dependent, and transactions may abort for reasons outside program control. The APIs are unsafe because transaction boundaries interact with memory, control flow, and unsupported instructions. `_xabort` immediate validation must remain exact. Tests avoid putting assertions inside transactions because a panic or debug behavior inside the transaction can itself abort.

## Test/Build Signals

Tests are gated with `#[simd_test(enable = "rtm")]`. `test_xbegin` retries transaction start and verifies a simple side effect only commits after `_xend`. `test_xabort` checks explicit abort behavior and `_xabort_code`. `test_xtest` confirms nontransactional state is `0` and transactional state is `1`. `assert_instr` checks `xbegin`, `xend`, `xabort`, and `xtest` emission.
