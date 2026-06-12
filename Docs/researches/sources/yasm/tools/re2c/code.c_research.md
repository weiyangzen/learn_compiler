# Research: sources/yasm/tools/re2c/code.c

## Purpose
`code.c` emits C scanner code from the DFA model, including action emission, transition strategies, bitmap optimization, fill handling, labels, and accept/backtracking logic.

## Important APIs/Data Structures
- `Action_emit()` writes code for match, enter, save, accept, move, and rule actions.
- `Go_genLinear()`, `Go_genBinary()`, `Go_genSwitch()`, `Go_genBase()`, and `Go_genGoto()` choose transition code shapes.
- `BitMap` stores reusable bitmap tests for base-state optimization when `-b` is enabled.
- SCC helpers and `DFA_findSCCs()` compute loop/depth information for fill needs.
- `DFA_emit()` orchestrates action insertion, base-state splitting, temporary output, bitmap generation, and final labels.

## Control Flow
The emitter first computes maximum fill depth and save points, inserts rule/accept states, splits self-looping base states, optionally builds bitmaps, then writes state labels and transition code. Rule actions restore source line directives and copy user action text through `SubStr_out()`.

## Dependencies
It depends on `globals.h` for flags and line counters, `dfa.h` for state/action types, `parse.h` for `line_source()`, and platform file APIs. On Windows it provides a replacement temporary-file helper.

## Integration Points
`actions.c` calls `DFA_emit()` after DFA construction. `main.c` configures flags such as `sFlag`, `bFlag`, `dFlag`, `iFlag`, and `vFillIndexes` that directly affect emitted code.

## Risks
Label tracking grows `vUsedLabels` with `realloc(vUsedLabels, vUsedLabelAlloc * 2)` without multiplying by element size; this is currently byte-sized but fragile. `-f` explicitly rejects multiple re2c blocks. The code generator mutates DFA state graph structure, so ownership and double-free assumptions are delicate.

## Test/Build Signals
Useful signals are generated scanners that compile and pass runtime tests under default, `-s`, `-b`, `-d`, `-i`, and `-f` modes. Inputs with trailing context and backtracking are especially important.
