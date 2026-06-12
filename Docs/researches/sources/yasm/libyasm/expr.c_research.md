# Research: sources/yasm/libyasm/expr.c

## Purpose

`expr.c` implements libyasm expression construction, simplification, traversal, copying, destruction, extraction, debug printing, and metadata queries. It is the core algebra engine used to represent assembler constants, symbols, registers, bytecode-relative terms, segment/offset expressions, and special substitution placeholders.

## Important APIs/Data Structures

- Expressions are `struct yasm_expr` nodes with an operator, virtual line, `numterms`, and a flexible trailing `terms` array of `yasm_expr__item`.
- Expression items wrap bytecode references, symbols, nested expressions, integers, floats, registers, and substitution indices.
- A static `itempool[31]` and `itempool_used` bitmap provide temporary item storage for item factory APIs (`yasm_expr_int`, `yasm_expr_sym`, etc.) before `yasm_expr_create()` consumes them.
- Simplification APIs include `yasm_expr__level_tree()` and the `yasm_expr_simplify` macro from the header.
- Internal transforms include negative distribution, operator leveling, integer constant folding, identity elimination, EQU expansion, bytecode-distance folding, and bytecode-distance substitution.
- Traversal/copy APIs include `yasm_expr__traverse_leaves_in_const`, `yasm_expr__traverse_leaves_in`, `yasm_expr__copy_except`, `yasm_expr__contains`, and `yasm_expr__subst`.

## Control Flow

Construction copies temporary itempool items into a new node, releases the itempool slots, strips nested identity nodes, records the source line, and immediately levels/simplifies one operator level. Full simplification through `yasm_expr__level_tree()` first expands EQU symbols with circular-reference detection, then transforms subtraction/negation into additive or multiplicative forms, recursively simplifies child expressions, handles `SEG(SEG:OFF)`, levels the current operator, optionally resolves bytecode distances, optionally invokes an extra transform, and recurses once more after those transforms.

`expr_level_op()` is the central local simplifier. It collapses identity wrappers, disables constant folding for nonnumeric operators, combines integer terms with `yasm_intnum_calc()`, removes algebraic identities such as `+0`, `*1`, and `|0`, levels associative operators by pulling child terms upward, and reallocates nodes to the required number of terms.

Bytecode-distance handling looks for `sym + (-1*sym)` or equivalent `precbc` pairs in the same section. It either replaces the positive term with a computed integer distance or with a substitution index and deletes the matching negative term.

Extraction helpers mutate expressions in place: `yasm_expr_extract_segoff()` returns the segment part and leaves the offset behind; `yasm_expr_extract_wrt()` returns the WRT target and leaves the left expression; the deep variant searches nested children.

## Dependencies

- Numeric behavior depends on `intnum.h`, `floatnum.h`, and `bitvect.h`.
- Symbol and EQU expansion use `symrec.h`; bytecode-distance folding uses `bytecode.h` and `section.h`.
- Diagnostics come from `errwarn.h`, notably circular-reference and arithmetic errors.
- Canonical term ordering uses `yasm__mergesort()` supplied outside the listed files.
- Debug printing references bytecode offsets and symbol names through bytecode/symrec APIs.

## Integration Points

The expression layer sits between parsers, symbol records, bytecode/value resolution, instruction operands, and architecture back ends. `insn.c` finalizes operands by simplifying memory and immediate expression trees. Numeric modules execute constant folding. Symbol resolution can inject EQU expansions, while bytecode layout can later resolve relative distances or substitute them for callback-managed handling.

## Risks

- The itempool is static global scratch state and assumes factories are consumed promptly; nested or concurrent construction can exhaust or corrupt expectations.
- Ownership is subtle: structure copies transfer item ownership, and deletion must recurse only when appropriate. Mistakes can leak or double-free intnums, floatnums, or subexpressions.
- `expr_destroy_each()` lacks braces around its `for` body, causing a duplicated-looking `expr_delete_term()` call after the loop in the source; this warrants caution when modifying destruction code.
- Expression simplification mutates and reallocates input nodes, so callers must always use returned pointers.
- EQU expansion detects circularity by expression pointer stack only; symbol-table behavior affects coverage.
- Bytecode-distance transforms require matching sections and labels; unresolved or cross-section symbols remain symbolic.

## Test/Build Signals

Relevant tests include expression folding, identity simplification, EQU expansion, circular reference diagnostics, unary/bitwise arithmetic, bytecode distance cases, and value-size propagation. Build signals include successful linkage with bitvector, symrec, bytecode, section, and mergesort implementations.
