# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/debug.rs

## Purpose
Generates builtin `Debug` implementations optimized for field count, enum shape, and the compiler's debug-format detail setting.

## Important APIs/Data Structures
- `expand_deriving_debug` creates a `TraitDef` for `fmt::Debug`.
- `show_substructure` generates the `fmt` method body.
- `show_fieldless_enum` handles all-fieldless enums with a direct match to variant names.
- Uses `FmtDebug::{None, Shallow, ...}` to adjust generated formatting detail.

## Control Flow
The generated method is `fmt(&self, f: &mut Formatter) -> fmt::Result`. If debug formatting is disabled, it returns `Ok(())`; in shallow mode, it writes only the type/variant name. Otherwise it distinguishes unit, tuple, and struct variants. Empty fields use `Formatter::write_str`; up to five fields call specialized `debug_*_fieldN_finish` helpers; larger arities build `names` and `values` arrays and call any-length formatter helpers. Fieldless enums are rendered by matching `self` to a string name.

## Dependencies
Uses generic derive framework, rustc AST builders, `rustc_session::config::FmtDebug`, `thin_vec`, and standard `fmt` paths.

## Integration Points
Called by builtin derive dispatch and consumes the generic engine's `SubstructureFields`. It relies on internal `Formatter` helper methods that match the generated function names.

## Risks
Formatter helper names are constructed dynamically and must match library APIs. Unsized last-field handling adds an extra reference only for the last field. The cutoff between specialized and array-based helpers affects code size and performance. Shallow/none modes must still type-check correctly.

## Test/Build Signals
Tests should cover unit/tuple/struct variants, large field counts, unsized last fields, all-fieldless enums, `-Z fmt-debug` modes, generic bounds, and emitted output equivalence with expected `Debug` formatting.
