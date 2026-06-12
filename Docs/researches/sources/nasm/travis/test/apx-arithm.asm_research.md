# Research: sources/nasm/travis/test/apx-arithm.asm

## Purpose
Large APX arithmetic encoding corpus comparing legacy, EVEX, NF, NDD/ENDD, REX2, extended registers, memory operands, and immediate forms.

## Important APIs/Data Structures
Defines testcase macro with SRC/BIN modes, BITS 64, raw byte lists, and source instruction forms for arithmetic mnemonics such as adc/add across register, memory, and immediate variants.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
APX encodings are dense and recently evolving; REX2/EVEX prefix bits, extended registers r25/r26, NF, and NDD/ENDD forms can regress independently.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
