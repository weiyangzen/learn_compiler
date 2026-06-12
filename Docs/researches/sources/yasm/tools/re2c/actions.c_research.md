# Research: sources/yasm/tools/re2c/actions.c

## Purpose
`actions.c` implements regex construction helpers, character-range operations, symbol-table lookup for named regexes, regex-to-instruction compilation, and the top-level `genCode()` pipeline into a DFA.

## Important APIs/Data Structures
- `Symbol_find()` interns named regex definitions using a linked list of `Symbol` records.
- `RegExp_fixedLength()`, `RegExp_calcSize()`, `RegExp_compile()`, `RegExp_split()`, and `RegExp_display()` operate on `RegExp` trees from `re.h`.
- `mkAlt()`, `mkDiff()`, `strToRE()`, `strToCaseInsensitiveRE()`, `ranToRE()`, `invToRE()`, and `mkDot()` build optimized regex trees from scanner tokens.
- `genCode(FILE *, RegExp *)` compiles regexes into `Ins` bytecode, constructs a `DFA`, emits C code, and frees transient instruction/DFA storage.

## Control Flow
Parser-created regex trees are normalized by range merging/difference helpers. `genCode()` partitions character classes, calculates instruction sizes, emits a compact NFA instruction array, optimizes trivial gotos/forks, builds a DFA with `DFA_new()`, and calls `DFA_emit()`.

## Dependencies
This file depends on `globals.h` for translation tables and output-line state, `parse.h` for symbols, `dfa.h`/`ins.h` for instruction and DFA structures, and `substr.h` string slices via included headers.

## Integration Points
`parser.c` calls the regex builders while parsing `/*!re2c` blocks. `dfa.c` consumes the compiled instruction array, and `code.c` emits the final scanner code. Character translation integrates with `main.c`'s `-e` option through `xlat`/`talx`.

## Risks
Memory ownership is informal; many regex/range allocations are not recursively freed. `AltOp_fixedLength()` appears to compute both lengths from `exp1`, which can underreport variable-length alternations. Character-class partitioning has delicate pointer-list manipulation and should be tested with overlapping ranges and inversions.

## Test/Build Signals
Good signals include building `re2c`, running it on examples with strings, ranges, inversions, closures, fixed repetitions, and trailing contexts, then compiling the generated scanner output.
