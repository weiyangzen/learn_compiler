# Research: sources/nasm/x86/preinsns.pl

## Purpose
This Perl preprocessor expands macro patterns in the x86 instruction source before the main `insns.pl` generator consumes them. It also adds implied instruction flags such as flag-setting and zero-upper behavior.

## Important APIs/Data Structures
The central data structure is `%macros`, with built-ins such as `arith`, `shift`, `eshift`, `xshift`, size macros derived from `@sizename`, `br`, `k`, and `hint_nops`. Helper functions include `parse_args`, `def_eightfold`, `substitute`, `subst_list`, `process_macro`, `adjust_fl_zu`, `adjust_instruction_flags`, and `process_insn`.

## Control Flow
The script opens an input and output path from argv, reads lines, and when a line begins with `$macro`, expands it into one or more instruction lines. Non-macro instruction lines are parsed into opcode, operands, encoding, and flags, then implied flags are added, killed patterns are dropped, encodings are tidied, and aligned output is written.

## Dependencies
It requires `x86/insns-iflags.ph` for flag parsing, merging, and implied flags. It depends on the instruction-source syntax consumed later by `insns.pl` and shares concepts from `bytecode.txt` such as operand encodings, VEX/EVEX modifiers, and size bytecodes.

## Integration Points
This script sits directly before `insns.pl` in the instruction-table build pipeline. Its output is still textual instruction data, but with repeated arithmetic/shift/branch/k-register patterns expanded and flags normalized.

## Risks
Macro expansion is powerful and regex-heavy, so malformed patterns can produce many wrong instruction rows. Flag inference uses broad opcode regexes; new instructions may be incorrectly tagged `FL`, `NF`, or `ZU` unless explicitly annotated. Size macros also alter LONG/NOLONG flags, making operand-size regressions possible.

## Test/Build Signals
Good signals are successful preprocessing of `insns.dat`, stable generated instruction counts downstream, and focused tests for arithmetic, shift, branch, k-register, APX, and VEX/EVEX forms.
