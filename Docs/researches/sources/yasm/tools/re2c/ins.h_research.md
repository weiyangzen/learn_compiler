# Research: sources/yasm/tools/re2c/ins.h

## Purpose
`ins.h` defines the compact instruction representation used as an intermediate NFA-like program before DFA construction.

## Important APIs/Data Structures
- `nChars` is fixed at 256 and `Char` is `unsigned char`.
- Instruction tags: `CHAR`, `GOTO`, `FORK`, `TERM`, and `CTXT`.
- `Ins` is a union with generic instruction fields (`tag`, mark bit, link) and character transition fields (`value`, `bump`, `link`).
- `isMarked()`, `mark()`, and `unmark()` manipulate the high bit of `tag` for graph traversal.

## Control Flow
There is no external control flow in the header, but traversal code in `actions.c` and `dfa.c` marks instructions while following closures and optimizations.

## Dependencies
It is included by `re.h` and indirectly by DFA/action code. It depends only on standard integer layout assumptions for bitwise tag marking.

## Integration Points
`actions.c` writes `Ins` arrays from regex trees, and `dfa.c` reads those arrays to construct DFA state kernels.

## Risks
The mark bit is stored in the same integer as the tag, so every tag comparison must mask or unmark correctly. The instruction layout is pointer-heavy and assumes allocated arrays remain stable until DFA construction completes.

## Test/Build Signals
Regexes involving alternation, closure, and character classes exercise all instruction tags. Memory-checking runs can catch bad bumps, links, or stale marks.
