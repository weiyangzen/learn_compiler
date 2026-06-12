# Research: sources/yasm/modules/parsers/gas/tests/datavis.asm

Purpose: GAS data and visibility regression. It exists as a focused assembler input rather than reusable library code.

Important APIs/data structures: The important surface is the assembly syntax itself: .extern/.global/.globl, sections, string directives, integer widths, .skip, BSS, and floating directives. Directives observed: .ascii, .asciz, .bss, .byte, .data, .data2, .double, .extern, .file, .float, .global, .globl, .hword, .int, .long. Instruction/data mnemonics observed: call.

Control flow: The test harness assembles this file from top to bottom, letting the selected parser/preprocessor transform directives, labels, expressions, and instructions into bytecode or diagnostics. Any expected output file next to it captures the intended byte stream or warning/error stream.

Dependencies: Depends on the relevant parser dialect, preprocessor selected by the test script, architecture instruction parser, object format selected by the wrapper, and adjacent expected-output artifacts.

Integration points: object-format symbol visibility plus data bytecode emission. The file is included in the suite by its directory Makefile include and executed through the corresponding `*_test.sh` wrapper.

Risks: Small syntax fixtures often encode edge-case compatibility; changing tokenization, line mapping, symbol resolution, or directive semantics can regress this file without touching broad assembler behavior. Error fixtures are especially sensitive to diagnostic ordering and line numbers.

Test/build signals: Expected artifacts/signals: sources/yasm/modules/parsers/gas/tests/datavis.hex, sources/yasm/modules/parsers/gas/tests/datavis.errwarn. A passing `out_test.sh` invocation for the suite is the primary signal.
