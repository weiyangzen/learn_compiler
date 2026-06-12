# Research: sources/yasm/modules/arch/lc3b/tests/lc3b-mp22NC.asm

## Purpose
`lc3b-mp22NC.asm` is an LC-3b assembler fixture that exercises instruction encoding, label arithmetic, PC/control-flow handling, word and byte memory stores, and dense data label resolution. The opening comment notes that it still needs a future update for multi-segment support, so the current fixture keeps the would-be `CodeSegment`, `AA`, `BB`, and `CC` regions as labels with commented `.SEGMENT` directives.

## Important APIs/Data Structures
- Labels `DONTBR`, `LOOP`, and `STOP` define the executable control-flow anchors.
- Base labels `AA`, `BB`, and `CC` serve as data-region origins for symbolic displacement expressions.
- `ADATA0` through `ADATA3F`, `BDATA0` through `BDATA3F`, and `CDATA0` through `CDATA3F` provide 64-word data tables initialized respectively with `0x600D`, `0xBADD`, and `0x5050`.
- The fixture uses LC-3b mnemonics and directives including `LEA`, `LD`, `ST`, `STB`, `ADD`, `AND`, `RSHFL`, `BRp`, `BRnzp`, `BR`, and `dw`.
- Offset operands such as `ADATA3F-AA`, `BDATA3D-BB`, and `CDATA37-CC` are the main symbolic-addressing data structure under test.

## Control Flow
Execution starts at `DONTBR`, initializes registers with the three data base addresses, performs loads and stores across the `AA`, `BB`, and `CC` regions, and uses arithmetic to form byte-store addresses near `CC`. It then zeroes and initializes loop counters, enters `LOOP`, repeatedly loads from all three data groups, decrements `R3` by adding `R4`, and branches back while the positive condition remains set. After the loop, the fixture performs final loads and stores, reaches `STOP`, and spins forever with `BRnzp STOP`; the repeated `BR DONTBR` block after `STOP` is encoded data/instruction coverage but is unreachable in normal execution.

## Dependencies
The file depends on Yasm's LC-3b architecture parser and encoder understanding LC-3b register names, condition-code branch suffixes, `dw` data declarations, byte stores, right-shift immediates, and symbol-difference expressions. It also depends on the surrounding LC-3b test harness to assemble it with the LC-3b architecture selected.

## Integration Points
This fixture is consumed by the LC-3b test runner through the tests directory included in `lc3b_test.sh`. It integrates with the assembler's symbol table, relocation/expression evaluator, LC-3b instruction matcher, and binary output path. Because it uses only labels instead of active segment directives, it also documents the current boundary of LC-3b multi-segment test coverage.

## Risks
- Re-enabling or changing the commented `.SEGMENT` directives would alter symbol offsets and may require expected-output updates.
- The fixture relies heavily on label-difference offsets; expression folding or relocation changes can break it even when instruction mnemonic parsing still succeeds.
- `STB` operations near computed negative offsets exercise byte-address behavior, so word-versus-byte address assumptions are a likely regression point.
- The infinite `STOP` loop is intentional for machine-code shape, but it means this fixture is suitable for assembly/output comparison rather than direct execution without an external stop condition.

## Test/Build Signals
Successful assembly through the LC-3b test harness is the primary signal. Useful regression signals include stable binary output for the fixture, correct resolution of `AA`/`BB`/`CC` relative offsets through `0x3F`, accepted LC-3b branch suffixes and immediates, and no accidental dependency on uncommented segment support.
