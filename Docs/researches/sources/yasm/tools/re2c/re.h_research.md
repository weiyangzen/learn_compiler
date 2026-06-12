# Research: sources/yasm/tools/re2c/re.h

## Purpose
`re.h` defines the regular-expression abstract syntax tree, character-class partition structures, ranges, and constructors used by the embedded re2c parser and compiler.

## Important APIs/Data Structures
- `ExtOp` stores counted-closure bounds.
- `CharPtn`/`CharSet` model character equivalence classes for DFA reduction.
- `Range` represents half-open character ranges `[lb, ub)`.
- `RegExpType` and `RegExp` model null, match, rule, alternation, concatenation, closure, and counted closure nodes.
- Static constructors allocate nodes and initialize variant fields.
- Declared helpers include `genCode()`, `mkDiff()`, `mkDot()`, `strToRE()`, `ranToRE()`, and `mkAlt()`.

## Control Flow
Inline constructors allocate and fill nodes; semantic processing occurs in `actions.c`. Parser functions build these nodes as they recognize grammar productions.

## Dependencies
It includes `token.h` and `ins.h`, linking regex rules to user code tokens and compiled instruction arrays.

## Integration Points
`parser.c` produces `RegExp` trees, `actions.c` transforms them into instruction arrays, and `dfa.c`/`code.c` consume the resulting compiled form.

## Risks
Constructors do not check allocation failure and do not initialize unused union fields. `RegExp_isA()` assumes non-null input. Ownership and recursive destruction are not defined, so long-running reuse would leak memory.

## Test/Build Signals
Compile and generation tests involving every `RegExpType` are the best signal. Counted closures and rule trailing context exercise the less common fields.
