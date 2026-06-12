# Research: sources/rust/compiler/rustc_pattern_analysis/src/rustc/print.rs

## Purpose

This file contains diagnostic-only pattern printers used by `rustc.rs` when converting `WitnessPat` values into user-facing strings. It replaces older synthetic-THIR printing with a small local representation focused on structs, enum variants, references, and slices.

## Important APIs/Data Structures

- `FieldPat` stores a field index, already-rendered pattern string, and whether that pattern is a wildcard.
- `EnumInfo` distinguishes enum variants from non-enum struct/tuple-like printing.
- `write_struct_like` prints ADTs, enum variants, tuple structs, record structs, tuple types, and unions.
- `write_ref_like` prints reference-pattern syntax with mutability.
- `write_slice_like` prints `[prefix, .., suffix]` style slice patterns.
- `start_or_comma` is a formatting helper for comma-separated lists.

## Control Flow

`write_struct_like` first identifies the variant/name to print. Enum variants for `Option` and `Result` omit full paths; other enum variants include the type path. Record structs skip wildcard fields and add `..` when fields remain unprinted, with a union-specific rule. Tuple-like forms print all subpatterns in parentheses and preserve single-element tuple commas. Reference and slice printers are straightforward wrappers around type mutability and prefix/suffix lists.

## Dependencies

It depends on `rustc_abi::{FieldIdx, VariantIdx}`, `rustc_middle::ty::{AdtDef, Ty, TyCtxt}`, `rustc_middle::bug`, and `rustc_span::sym`.

## Integration Points

`RustcPatCtxt::print_witness_pat` constructs `FieldPat` values and calls these functions when printing struct, enum, union, reference, and slice witnesses. The output feeds diagnostics such as uncovered patterns and omitted non-exhaustive variants.

## Risks

The printer is diagnostic-only and simplified; it must not be treated as a full THIR/HIR pretty-printer. Wildcard elision in record structs affects clarity and must preserve valid pattern syntax. Special-casing `Option` and `Result` changes displayed paths and should stay aligned with rustc diagnostic style. Union printing avoids `..` unless no field was printed, which is important for valid witness suggestions.

## Test/Build Signals

Rustc UI diagnostics are the main signal, especially tests asserting missing pattern strings for structs, enums, tuples, references, slices, arrays, unions, `Option`, and `Result`. Build failures would usually show as rustc API drift in type/variant access.
