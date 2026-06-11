# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.td

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.td`
The main ISA/selection specification. It defines custom SD nodes, asm operands, complex patterns, pseudos, branches/calls/moves/arithmetic/single-operand instructions, aliases, load/store patterns, wrapper/call lowering patterns, and several peepholes; this file is the highest-value study target because it explains both encoding families and selector intent in one place, with the main risk being hidden semantic assumptions in defs/uses/constraints.
