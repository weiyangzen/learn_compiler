# Research: sources/valgrind/VEX/priv/ir_match.c

## Purpose

`ir_match.c` implements a small recursive matcher for VEX `IRExpr` trees. It compares a pattern expression against a candidate expression and records subexpressions matched by `Iex_Binder` leaves into a `MatchInfo` result.

The matcher is intentionally narrow. It supports only the expression forms needed by its users: binders, unary ops, binary ops, loads, and constants. Unsupported pattern tags trigger a panic rather than a failed match.

## Important APIs/Data Structures

- `matchIRExpr(MatchInfo *mi, const IRExpr *p, const IRExpr *e)` is the only exported function in this file.
- `MatchInfo` is declared in `ir_match.h` and contains `bindee[N_IRMATCH_BINDERS]`, currently four slots.
- Pattern leaves use `IRExpr_Binder(n)` to capture a candidate subexpression into `mi->bindee[n]`.
- Internal `setBindee` validates binder indexes and rejects attempts to bind the same slot twice during one match.
- Internal `matchWrk` performs the recursive comparison.

## Control Flow

`matchIRExpr` clears every bindee slot to `NULL`, then calls `matchWrk`.

`matchWrk` switches on the pattern tag. For `Iex_Binder`, it stores the current candidate expression in the numbered binder slot and succeeds. For `Iex_Unop` and `Iex_Binop`, it first checks that the candidate has the same tag and operation, then recursively matches each argument. For `Iex_Load`, it checks load tag, endianness, result type, and recursively matches the address. For `Iex_Const`, it requires a candidate constant and compares values with `eqIRConst`.

If a structural or opcode/type check fails, the function returns `False`. If the pattern contains any other expression tag, it prints the pattern expression and panics with `vpanic("match")`.

## Dependencies

The file includes `main_util.h` and `ir_match.h`. Through the header it depends on `libvex_basictypes.h` and `libvex_ir.h`.

Runtime dependencies include `vpanic`, `ppIRExpr`, and `eqIRConst`. It relies on the exact `IRExpr` union layout and tag names from `libvex_ir.h`.

## Integration Points

This file is a helper for IR rewrite and optimization code that wants concise tree matching without writing custom recursive comparisons. Patterns are generally declared and allocated through the macros in `ir_match.h`, then passed with candidate expressions to `matchIRExpr`.

The matcher integrates with `ir_defs.c` through `eqIRConst` and pretty-printing on unexpected pattern tags. It also relies on `IRExpr_Binder` constructors from the IR definition layer.

## Risks

- Reusing a binder number twice in one pattern is a hard error, not an equality constraint. `setBindee` panics if a bindee slot is already set.
- Only four binders are available. Patterns needing more captures require changing `N_IRMATCH_BINDERS` and all consumers that assume the current size.
- The matcher does not support many expression tags, including `Get`, `GetI`, `RdTmp`, `Qop`, `Triop`, `CCall`, and `ITE`. Such tags are fine as captured candidate subtrees, but not as structural pattern nodes unless support is added.
- Captured bindees are borrowed pointers into the candidate expression tree. Callers must not assume ownership or mutate through them unless the surrounding IR ownership allows it.
- Match failure after an earlier binder capture leaves partial state in `MatchInfo`. The top-level function clears state before matching, but `matchWrk` does not roll back partial captures on deeper failure.

## Test/Build Signals

No build or tests were run for this report. Useful checks would include unit-style matches for unary, binary, load, and constant patterns; binder index boundary tests; repeated-binder rejection; mismatch paths that return `False`; and unsupported pattern tags that deliberately hit the panic path.

Build failures would primarily indicate signature drift in `ir_match.h`, `IRExpr` layout changes in `libvex_ir.h`, or missing declarations for `eqIRConst` and `ppIRExpr`.
