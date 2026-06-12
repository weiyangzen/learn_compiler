# Research: sources/valgrind/coregrind/m_debuginfo/priv_d3basics.h

## Purpose

`priv_d3basics.h` defines the core DWARF constants and expression-evaluation interfaces used by Valgrind debuginfo code. It collects DWARF tag, language, form, attribute, encoding, operation, unit, line-content, range-list, and location-list enumerations, then declares helpers for printing and evaluating DWARF guarded expressions.

The header is a shared vocabulary layer: parsers can map raw DWARF numbers into typed enum names, while later debuginfo code can evaluate location expressions against register and debug-info context.

## Important APIs/Data Structures

- DWARF enumerations:
  - `DW_TAG` for DIE tags.
  - `DW_children` for abbreviation child flags.
  - `DW_LANG` for source languages.
  - `DW_FORM` for attribute forms.
  - `DW_AT` for attributes.
  - `DW_ATE` for type encodings.
  - `DW_OP` for DWARF expression operations.
  - `DW_UT` for unit types.
  - `DW_LNCT` for line table content kinds.
  - `DW_RLE` for range-list entries.
  - `DW_LLE` for location-list entries.
- User extension ranges:
  - `DW_TAG_lo_user`, `DW_TAG_hi_user`
  - `DW_AT_lo_user`, `DW_AT_hi_user`
- Pretty-printer declarations:
  - `ML_(pp_DW_children)`
  - `ML_(pp_DW_TAG)`
  - `ML_(pp_DW_FORM)`
  - `ML_(pp_DW_AT)`
  - `ML_(pp_DW_LLE)`
  - `ML_(pp_DW_RLE)`
- Expression data structures:
  - `GExpr`, a variable-length guarded-expression payload wrapper.
  - `RegSummary`, carrying `ip`, `sp`, and `fp`.
  - `GXResult`, returning `GXR_Failure`, `GXR_Addr`, `GXR_Value`, or `GXR_RegNo` plus a `UWord`.
- Expression/CFA APIs:
  - `ML_(pp_GX)`
  - `ML_(pp_GXResult)`
  - `ML_(evaluate_GX)`
  - `ML_(evaluate_Dwarf3_Expr)`
  - `ML_(evaluate_trivial_GX)`
  - `ML_(get_CFA)`

## Control Flow

This header itself has no implementation flow, but it documents the guarded-expression format consumed by evaluators. A `GExpr` payload starts with `biasMe` and an `isEnd` byte, followed by zero or more guarded blocks of `Addr aMin`, `Addr aMax`, `UShort nbytes`, expression bytes, and trailing `isEnd`. `ML_(evaluate_GX)` selects the guarded expression whose address range contains `regs->ip`, optionally biases ranges using `DebugInfo`, and delegates expression bytecode evaluation to `ML_(evaluate_Dwarf3_Expr)`.

`ML_(evaluate_Dwarf3_Expr)` evaluates a single DWARF expression with optional frame-base expression support and may call back into guarded-expression evaluation. `ML_(evaluate_trivial_GX)` is a restricted path for manifest constants. `ML_(get_CFA)` computes a call frame address from instruction, stack, and frame pointers plus accessible address bounds.

## Dependencies

The header includes `pub_core_basics.h` for `Addr` and core scalar types and `pub_core_debuginfo.h` for `DebugInfo`. The declared evaluators also depend on `HChar`, `UChar`, `UShort`, `UWord`, and `Bool` from Valgrind core headers. DWARF enum values are sourced from standard DWARF versions and known vendor extensions, but this file is the local authoritative mapping for users of the header.

## Integration Points

- Debuginfo parsers consume the enum constants when decoding `.debug_info`, `.debug_abbrev`, `.debug_loc*`, `.debug_rnglists`, line tables, and expression bytecode.
- Pretty-printer declarations allow diagnostics to turn numeric DWARF values into readable names.
- `GExpr` and evaluator declarations bridge parsed DWARF location data to runtime address/value/register resolution.
- `RegSummary` is the narrow register context passed to expression evaluation; this intentionally limits the evaluator to IP/SP/FP-centric cases.
- `DebugInfo` provides object-specific context such as text bias and frame-base information.

## Risks

- The enum tables must track DWARF evolution and vendor extensions; missing constants can reduce parser fidelity or diagnostics.
- `GExpr` uses a zero-length payload and self-describing byte layout, so producers and consumers must agree exactly on field sizes, ordering, range semantics, and termination.
- Address range semantics are subtle: `aMax` is stored as inclusive and differs from DWARF location-list convention by one.
- Expression evaluation can fail when register context is missing, when frame base is required but absent, or when an expression uses unsupported DWARF operations.
- `RegSummary` only carries IP/SP/FP, so expressions depending on arbitrary registers may not be representable through this interface.

## Test/Build Signals

Build signals are successful inclusion with `pub_core_basics.h` and `pub_core_debuginfo.h` and matching implementations for all declared `ML_` functions. Functional signals include pretty-printer coverage for known and unknown enum values, guarded-expression parse/evaluate tests for unconditional and IP-selected ranges, frame-base recursion tests, trivial constant evaluation, unsupported-operation failure tests, and CFA computation tests over valid and invalid accessible address bounds.
