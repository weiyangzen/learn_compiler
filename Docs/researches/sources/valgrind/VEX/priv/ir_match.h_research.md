# Research: sources/valgrind/VEX/priv/ir_match.h

## Purpose

`ir_match.h` declares VEX's lightweight IR expression pattern-matching facility. It defines macros for declaring persistent pattern expressions, the binder-result structure, and the exported `matchIRExpr` function implemented in `ir_match.c`.

The header is deliberately small: patterns are ordinary `IRExpr*` trees with `Iex_Binder` leaves, so users can build patterns with normal IR constructors and then match them against candidate IR expressions.

## Important APIs/Data Structures

- `DECLARE_PATTERN(_patt)` declares a static `IRExpr*` pattern pointer initialized to `NULL`.
- `DEFINE_PATTERN(_patt, _expr)` lazily constructs a pattern once. It asserts that allocation starts in `VexAllocModeTEMP`, temporarily switches to `VexAllocModePERM`, assigns the pattern expression, then restores temporary allocation mode.
- `N_IRMATCH_BINDERS` is currently `4`, defining the number of binder slots available in one match.
- `MatchInfo` stores matched candidate subexpressions in `const IRExpr* bindee[N_IRMATCH_BINDERS]`.
- `matchIRExpr(MatchInfo *mi, const IRExpr *p, const IRExpr *e)` clears and fills `MatchInfo`, returning `True` when the pattern matches the candidate.

## Control Flow

The header itself has no runtime control flow beyond the `DEFINE_PATTERN` macro. That macro performs lazy initialization: if the pattern pointer is still `NULL`, it switches the VEX allocator to permanent mode, builds the supplied expression, stores it, then restores temporary mode.

The intended user flow is to declare a static pattern, define it before use with an expression containing zero or more `IRExpr_Binder(n)` leaves, call `matchIRExpr`, and read any captured subexpressions from `MatchInfo.bindee`.

## Dependencies

The header includes `libvex_basictypes.h`, `libvex_ir.h`, and `main_util.h`. It directly uses `Bool`, `IRExpr`, `vassert`, `vexGetAllocMode`, `vexSetAllocMode`, `VexAllocModeTEMP`, `VexAllocModePERM`, and `NULL`.

It depends on IR constructors and allocation-mode behavior provided elsewhere in VEX. The matcher implementation depends on `eqIRConst` and expression pretty-printing from the IR definition layer.

## Integration Points

The main integration point is optimizer or rewrite code that wants reusable patterns without reallocating them in the temporary arena each time. `DEFINE_PATTERN` intentionally places pattern trees in permanent allocation mode so static pattern pointers remain valid across temporary allocation resets.

`ir_match.c` consumes the `MatchInfo` and `N_IRMATCH_BINDERS` definitions and supplies the actual matching logic. Users integrate by building pattern trees using the public IR constructors from `ir_defs.c` and `libvex_ir.h`.

## Risks

- `DEFINE_PATTERN` assumes it is called while VEX is in temporary allocation mode and unconditionally restores that mode. Calling it from a different allocator context trips assertions or restores the wrong allocation mode.
- The macro is not thread-safe. Concurrent first use of the same static pattern could race on `_patt` and allocator mode.
- Binder capacity is fixed at four slots. Pattern authors must keep binder indexes in range.
- Because patterns are ordinary IR trees, unsupported structural tags are not prevented by the header. They will fail later in `ir_match.c` by panic rather than by a clean non-match.
- Permanent allocation is appropriate for static reusable patterns, but accidental use for dynamic patterns can leak memory for the lifetime of the VEX process.

## Test/Build Signals

No build or tests were run for this report. Useful verification after header changes would include compiling all matcher users, checking that `DEFINE_PATTERN` still preserves allocation mode, and running pattern matches that cover zero binders, all four binder slots, and out-of-range binder rejection in the implementation.

Build failures would likely surface where users rely on the macro names, `MatchInfo` layout, or the `matchIRExpr` signature.
