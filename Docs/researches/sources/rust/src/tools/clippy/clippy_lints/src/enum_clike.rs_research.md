# Research: sources/rust/src/tools/clippy/clippy_lints/src/enum_clike.rs

## Purpose
Defines `ENUM_CLIKE_UNPORTABLE_VARIANT`, a correctness lint for C-like enums using `repr(isize)` or `repr(usize)` whose discriminants fit on 64-bit targets but not 32-bit targets.

## Important APIs/Data Structures
`UnportableVariant` is a `LateLintPass`. It inspects HIR `ItemKind::Enum`, variant discriminant anonymous constants, rustc layout pointer width, and evaluated constants converted through `mir_to_const`.

## Control Flow
The pass only runs on 64-bit compilation targets. For each explicit discriminant, it obtains the discriminant type, evaluates the constant, normalizes enum ADT discriminant type if needed, and lints `isize` values outside `i32` range or `usize` values above `u32::MAX`.

## Dependencies
Uses `clippy_utils::consts`, rustc constant evaluation, `IntTypeExt`, HIR items, and type-kind inspection.

## Integration Points
This is a late item lint that relies on rustc's target data layout. It does not provide a fix; it identifies variants that become non-portable across pointer widths.

## Risks
Only explicit discriminants are checked. Constant evaluation failures silently skip. Behavior intentionally depends on the host target pointer width, so compile target selection matters.

## Test/Build Signals
Tests should run with 64-bit target assumptions and include signed and unsigned pointer-sized reprs, in-range values, out-of-range values, and constants that require evaluation.
