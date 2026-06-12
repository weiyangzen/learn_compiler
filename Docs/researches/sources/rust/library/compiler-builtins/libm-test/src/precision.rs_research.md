# Research: sources/rust/library/compiler-builtins/libm-test/src/precision.rs

## Purpose

Centralizes expected precision, tolerated ULP differences, and per-input validation overrides. It keeps known basis disagreements and known implementation inaccuracies localized rather than weakening all checks.

## Important APIs/Data Structures

`SpecialCase` implements `MaybeOverride<Input>` for many input tuple shapes. `default_ulp(ctx)` selects a routine-family tolerance or returns `None` for non-float outputs. `CheckAction` communicates validation behavior: normal success, ULP override, expected failure, custom result, or skip. Helper paths `unop_common`, `binop_common`, and `int_float_common` encode shared exception logic.

## Control Flow

A `CheckCtx` is created with `default_ulp`. During validation, `CheckOutput` asks `SpecialCase::check_float` or `check_int` for the input shape. The override can skip validation, expect failure, customize the result, or adjust ULP. Otherwise validation proceeds with the routine's default tolerance. Additional branches account for x86 without SSE2, Musl basis differences, Bessel blowups, lgamma zero behavior, NaN payload rules, and signed-zero issues.

## Dependencies

The file depends on `BaseName`, `Identifier`, `CheckBasis`, `CheckCtx`, numeric traits `Float` and `Int`, and `libm::support::CastFrom`. It is consumed by `test_traits.rs` through the `MaybeOverride` trait and by `lib.rs` through `default_ulp` re-export.

## Integration Points

This is the policy layer between raw outputs and test pass/fail decisions. Changes here affect Musl comparison, MPFR comparison, standalone case validation, and extensive tests. It is also where architecture-specific build cfgs such as `x86_no_sse2` alter expected precision.

## Risks

Overly broad skips can hide real regressions, while overly strict ULP limits can make tests flaky across bases or architectures. Expected-failure logic intentionally inverts pass/fail, so stale xfails become failures and need maintenance.

## Test/Build Signals

Signals are assertion failures with context from `test_traits.rs`, stale-xfail messages, and architecture/basis-specific precision failures. The absence of a default ULP for float-returning functions causes a validation panic, making new operations visible quickly.
