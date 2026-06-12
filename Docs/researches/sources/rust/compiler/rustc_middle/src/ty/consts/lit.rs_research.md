# Research: sources/rust/compiler/rustc_middle/src/ty/consts/lit.rs

## Purpose

`ty/consts/lit.rs` defines literal-to-constant query input and a helper for checking whether an AST literal can match a target type. It is used during const/literal lowering and pattern handling.

## Important APIs/Data Structures

`LitToConstInput<'tcx>` stores the absolute literal kind, optional target type, and a negative flag. `const_lit_matches_ty` checks compatibility between a `LitKind`, `Ty`, and negativity.

## Control Flow

`const_lit_matches_ty` pattern-matches literal kinds against type kinds. It accepts string literals for `&str`, and for bare `str` when deref patterns are enabled. It accepts byte strings for references to `[u8]`/`[u8; N]`, and bare slices/arrays under deref patterns. It checks byte, C string, integer suffix and negativity rules, bool, float suffixes, char, and error literals. Unsigned integer literals are rejected when negative.

## Dependencies

The file depends on AST literal kinds and suffix types, HIR lang items for `CStr`, stable hashing, feature gates from `TyCtxt`, and type kinds from `ty`.

## Integration Points

The `tcx.lit_to_const` query receives `LitToConstInput`. Pattern checking and constant lowering can call `const_lit_matches_ty` before interpreting a literal as a typed const, including feature-gated deref-pattern behavior.

## Risks

Literal matching must mirror language typing rules, suffix behavior, and feature gates. Negative unsigned literals need special care because the literal stores the absolute value and a separate `neg` flag. Deref-pattern feature handling broadens accepted bare string/byte-string forms.

## Test/Build Signals

Build signals include literal lowering and const query provider compilation. Test signals should cover string, byte string, C string, byte, signed/unsigned/unsuffixed integers with negative flags, floats, bools, chars, error literals, and deref-pattern feature-gated matching.
