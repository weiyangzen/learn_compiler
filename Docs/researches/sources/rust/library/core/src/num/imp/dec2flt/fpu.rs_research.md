# Research: sources/rust/library/core/src/num/imp/dec2flt/fpu.rs

## Purpose

`fpu.rs` provides the architecture-specific guard used by the decimal-to-float fast path to avoid excess intermediate precision. Its main role is working around x87 behavior on 32-bit x86 targets without SSE2, where default 80-bit arithmetic can produce double-rounding results.

## Important APIs and Data Structures

- `set_precision<T>()` is re-exported as `pub(super)` and called by `Decimal::try_fast_path`.
- On affected x86 targets, `FPUControlWord(u16)` stores the old x87 control word and restores it on `Drop`.
- On other targets, `set_precision<T>()` is a no-op returning `()`.

## Control Flow

The x86 implementation reads the current control word with `fnstcw`, chooses the precision-control bits from `size_of::<T>()`, writes the adjusted control word with `fldcw`, and returns a guard. When the guard is dropped, it restores the saved word. Non-x87 configurations compile a trivial module.

## Dependencies

The x86 path depends on `core::arch::asm` and target configuration gates. It is intentionally local to dec2flt because changing FPU global state is otherwise outside normal Rust assumptions.

## Integration Points

`decimal.rs` creates the guard before native float arithmetic in `try_fast_path`. This keeps fast-path arithmetic aligned with the target float width before returning to the caller in `dec2flt::dec2flt`.

## Risks

The file explicitly acknowledges undefined-behavior risk from altering global FPU state while Rust code runs. Compiler movement of unrelated floating operations into the guarded region would be especially risky for 32-bit precision. Any future refactor should keep the guarded scope as narrow as possible.

## Test and Build Signals

The important build signal is successful compilation on `target_arch = "x86"` with and without `sse2`, plus non-x86/no-op targets. Runtime signals are fast-path parsing cases that historically fail under double rounding on x87.
