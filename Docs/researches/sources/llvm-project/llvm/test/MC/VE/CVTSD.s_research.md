# Research: sources/llvm-project/llvm/test/MC/VE/CVTSD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CVTSD.s`
Tests `cvt.s.d` from double to single with reg/immediate inputs. Integration role is validating FP narrowing encoding and canonical disassembly. Study note: identical operand patterns across conversion files make opcode-byte deltas the main signal.
