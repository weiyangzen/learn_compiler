# Research: sources/rust/compiler/rustc_abi/src/lib.rs

## Purpose

This file is the root of the `rustc_abi` crate. It defines the compiler-facing vocabulary for binary interface reasoning: target data layout parsing, primitive size/alignment models, scalar validity ranges, field and variant layout shapes, backend representation classes, niche encoding, and pointer metadata hints. The crate documentation emphasizes that ABI is broader than calling convention details, so this root exports and defines the shared types used by target code, layout calculation, codegen backends, and tools such as rust-analyzer.

## Important APIs and Data Structures

- Module exports: `callconv`, `canon_abi`, `extern_abi`, and `layout` provide calling-convention registers, canonical ABI categories, external ABI names/status, and layout calculators/types. Nightly-only exports include `Layout`, `TyAbiInterface`, and `TyAndLayout`.
- `ReprFlags` and `ReprOptions` encode user `repr(...)` choices such as C, SIMD, transparent, linear, randomized layout, scalable vectors, packed/aligned layout, discriminant integer type, and non-Rustic indirect passing.
- `TargetDataLayout` stores endian, integer/float/vector alignments, address-space pointer specifications, instruction address space, default address space, and the minimum C enum size.
- `TargetDataLayout::parse_from_llvm_datalayout_string` parses LLVM-style data-layout strings into the compiler model and reports `TargetDataLayoutError` variants for malformed address spaces, bit widths, alignments, inconsistent target facts, and unknown pointer specs.
- `Size`, `Align`, and `AbiAlign` are the central layout units. `Size` supports byte/bit conversion, alignment, checked layout arithmetic bounded by `TargetDataLayout`, integer truncation, and sign extension. `Align` enforces power-of-two alignments up to LLVM's inherited maximum. `AbiAlign` wraps ABI-required alignment.
- `IntegerType`, `Integer`, `Float`, `Primitive`, and `Scalar` model scalar machine values, including signedness, target-dependent pointer-sized integers, scalar size/alignment, initialized validity ranges, and union scalars that allow undef.
- `WrappingRange` models inclusive wrapping valid-value ranges matching LLVM `!range` metadata semantics. It provides containment, range containment, unsigned/signed wrap classification, and full-range detection.
- `FieldsShape`, `Variants`, `TagEncoding`, `Niche`, `LayoutData`, and `VariantLayout` describe structural layout: field offsets/order, single or multi-variant layouts, direct versus niche enum tags, available invalid scalar values, aggregate metadata, and extracted variant layouts.
- `BackendRepr` describes how a value is represented to codegen: scalar, scalar pair, fixed SIMD vector, scalable SIMD vector, or memory. Helper methods classify sizedness, scalar ABI alignment/size, bool/signed scalars, union conversion, and ABI-equivalent representations.
- `AddressSpace`, `PointerKind`, and `PointeeInfo` carry address-space-specific pointer layout and optional backend hints about reference/box safety, dereferenceability size, and guaranteed alignment.

## Control Flow

Most of this file is data modeling plus small methods. The main algorithmic flow is `TargetDataLayout::parse_from_llvm_datalayout_string`: it initializes defaults, splits the LLVM data-layout string by `-`, parses known spec families (`e`/`E`, `P`, `a`, float alignments, pointer specs, integer alignments, vector alignments), updates the relevant fields, inherits instruction address-space pointer info from the default address space when necessary, and returns the completed layout.

Layout helper methods are deliberately local and compositional. `Size::checked_add` and `checked_mul` consult `HasDataLayout` to reject object sizes at or above the target object-size bound. `BackendRepr::scalar_size` computes scalar-pair padding by aligning the second scalar after the first and then aligning the total to the pair's maximum scalar alignment. `Niche::reserve` computes whether enough invalid values are available, then selects a start or end side of the valid range to reserve encodings, with special handling intended to prefer zero niches for simple two-variant enums where possible.

## Dependencies

The file depends on standard library formatting, numeric, parsing, range, and operator traits. External crate dependencies used directly here include `bitflags`, `rustc_hashes::Hash64`, and `rustc_index::{Idx, IndexSlice, IndexVec}`. Nightly-feature builds additionally depend on rustc-internal diagnostic, stable hashing, macro, span, and iterator-step support. It also depends on sibling modules for calling convention, canonical ABI, external ABI, and layout implementation.

## Integration Points

`rustc_abi` is foundational API rather than a final implementation layer. The exported layout and ABI types are consumed by target specification code, layout calculators, const-eval/tag handling, and codegen backends. `HasDataLayout` lets any context expose a `TargetDataLayout` for size and alignment calculations. Generic `FieldIdx` and `VariantIdx` parameters preserve compatibility with rustc internals and rust-analyzer. The parsed target layout is the bridge between LLVM data-layout syntax and rustc's representation of pointer sizes, alignments, address spaces, and vector ABI alignment.

## Risks

Several methods intentionally panic on unsupported pointer sizes, unknown address spaces, invalid scalar/backend usage, or impossible field-shape assumptions. `Size` arithmetic operators are panicking conveniences, while layout computation should prefer checked methods. Address-space pointer specifications are partially modeled; unknown alphabetic pointer spec suffixes are rejected, and fat-pointer support is currently recorded but not deeply reflected. `WrappingRange` and `Niche::reserve` have subtle wrapping arithmetic that directly affects enum layout and niche optimization. The file also contains feature-gated behavior, so stable and nightly builds expose different traits, derives, diagnostics, and exports.

## Test and Build Signals

The crate root includes `#[cfg(test)] mod tests`, with direct coverage in `src/tests.rs` for alignment constants and wrapping range containment. Build behavior is sensitive to the `nightly` feature because many derives, diagnostics, and public exports are gated. The data-layout parser has rich error types, but this listed file's local tests do not exhaustively cover parser branches, target consistency checks, niche reservation, or backend representation equivalence.
