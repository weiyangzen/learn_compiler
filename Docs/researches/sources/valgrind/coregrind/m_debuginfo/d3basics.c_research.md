# Research: sources/valgrind/coregrind/m_debuginfo/d3basics.c

## Purpose
This file provides basic DWARF3-and-later debug-info helpers: pretty-printers for DWARF constants, LEB128 readers, architecture-specific DWARF register lookup, section-bias adjustment, guarded-expression evaluation, trivial constant-expression evaluation, and guarded-expression pretty-printing.

## Important APIs and Data Structures
- Pretty-printer APIs include `ML_(pp_DW_children)`, `ML_(pp_DW_TAG)`, `ML_(pp_DW_FORM)`, `ML_(pp_DW_AT)`, `ML_(pp_DW_LLE)`, and `ML_(pp_DW_RLE)`.
- Expression APIs include `ML_(evaluate_Dwarf3_Expr)`, `ML_(evaluate_GX)`, `ML_(evaluate_trivial_GX)`, `ML_(pp_GXResult)`, and `ML_(pp_GX)`.
- Internal helpers include `read_leb128`, `read_leb128U`, `read_leb128S`, `get_Dwarf_Reg`, and `bias_address`.
- Core data structures are `GExpr`, `GXResult`, `RegSummary`, `DebugInfo`, and temporary `MaybeULong` results.

## Control Flow
- Pretty-printer functions are switch tables mapping known DWARF enum values to stable names, falling back to `???` labels.
- `ML_(evaluate_Dwarf3_Expr)` first handles pure register-name expressions, then interprets a DWARF stack machine with a fixed 20-entry stack.
- The evaluator supports address constants with section biasing, frame-base-relative expressions, selected base-register expressions, dereferences guarded by client address validation, constants, stack operations, arithmetic, comparisons, branches, CFA lookup, implicit values, and stack values.
- Unsupported operations such as TLS push address and entry-value fail with diagnostic strings rather than producing guessed results.
- `ML_(evaluate_GX)` scans guarded expression ranges and evaluates the expression whose address range contains `regs->ip`, or the single unrestricted guard when no registers are supplied.
- `ML_(evaluate_trivial_GX)` ignores guard ranges and accepts only simple manifest constants that all guards agree on.

## Dependencies
- Includes public debuginfo, libc, assertion, print, options, XArray, VKI, and address-space manager headers.
- Uses private debuginfo headers `priv_misc.h`, `priv_image.h`, `priv_d3basics.h`, and `priv_storage.h`.
- Depends on `VG_(am_is_valid_for_client)` before dereferencing client memory.
- Uses `ML_(get_CFA)` and architecture-specific register-number conventions from `RegSummary`.

## Integration Points
- DWARF readers use the pretty-printers and expression evaluators while parsing attributes, locations, ranges, and frame-related metadata.
- Storage and lookup paths receive evaluated addresses or failure reasons through `GXResult`.
- Stack unwinding and variable-location resolution depend on correct register mapping and CFA evaluation.
- Section-bias adjustment ties debug SVMAs to actual loaded addresses recorded in `DebugInfo`.

## Risks
- The evaluator intentionally supports a subset of DWARF operations; unsupported TLS, entry-value, pieces, and some register/value forms can limit variable-location fidelity.
- Fixed expression stack depth can reject deeply nested expressions.
- Register-number mapping is duplicated from other DWARF logic and can drift by architecture.
- Branch bound checks and expression pointer arithmetic are delicate because malformed debug info is untrusted input.
- Trivial-expression evaluation is explicitly a special-case kludge and may reject valid constant expressions.

## Test and Build Signals
- DWARF parsing tests should cover pretty-printer coverage, LEB128 signed/unsigned decoding, section biasing, register-relative locations, frame-base expressions, CFA-based expressions, dereference validation, and failure paths.
- Cross-architecture builds are necessary because `get_Dwarf_Reg` is platform-specific.
- Debug-info regression tests should verify variable locations and line/symbol information from ELF/DWARF objects using supported operations.
- Malformed DWARF tests should confirm graceful `GXR_Failure` results rather than crashes.
